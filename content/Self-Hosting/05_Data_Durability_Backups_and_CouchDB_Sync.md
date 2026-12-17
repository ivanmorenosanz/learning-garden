---
tags: [self-hosting, backups, durability, couchdb, sync, learning]
created: 2026-12-15
updated: 2026-12-17
source:
  - "Apache CouchDB documentation: replication and MVCC — https://docs.couchdb.org/en/stable/replication/index.html"
  - "Apache CouchDB documentation: document revision tree and conflicts — https://docs.couchdb.org/en/stable/replication/conflicts.html"
  - "SQLite documentation: the backup API and .backup command — https://www.sqlite.org/backup.html"
  - "rsync man-page: --link-dest and hardlinked backups — https://download.samba.org/pub/rsync/rsync.html"
  - "PostgreSQL documentation: pg_dump — https://www.postgresql.org/docs/current/app-pgdump.html"
---

# 05 — Data Durability, Backups and CouchDB Sync

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/04_DNS_TLS_Reverse_Proxies_and_WireGuard|04 — DNS, TLS, reverse proxies and WireGuard]] · Next: [[Self-Hosting/06_Observability_Monitoring_and_Alerting|06 — Observability, monitoring and alerting]]

Layers 0–3 built a machine that runs services and lets the right people reach them. Layer 4 asks the colder question: *when — not if — a disk dies, a host is rebuilt, a fat-fingered command runs, or a sync goes wrong, what is your data's story?* A service being up is not evidence its data is safe; durability is a separate discipline with its own vocabulary (RPO, RTO), its own safe-copy mechanics for live databases, its own snapshot economics with hardlinks, and — for document stores like CouchDB that synchronise between devices — its own theory of what "the same document" even means. This chapter builds all four.

---

## 1. The 3-2-1 rule, and the two numbers that give it meaning

The **3-2-1 rule** is the minimum viable posture, stated as arithmetic: keep **3** copies of anything you cannot afford to lose, on **2** different kinds of media, with **1** copy off-site (physically elsewhere). Each number kills a distinct failure: the extra copies kill accidental deletion and corruption; the second medium kills "the one disk type had a bad batch"; the off-site copy kills fire, theft and flood. A backup that lives only on the same host as the original is not a copy — it is a second chance for the same disk to lose both, which chapter 01's failure-domain thinking already told you.

Two numbers turn "we have backups" from a vibe into an engineering commitment:

- **RPO (Recovery Point Objective)** — *how much data may we lose?* It is a duration: a nightly backup promises an RPO of at most 24 hours (worst case, you lose a day's changes); a hourly snapshot job promises one hour. RPO is chosen by what the data is worth, and it *sets the backup frequency* — you cannot promise a one-hour RPO with a nightly job, no matter how good the job is.
- **RTO (Recovery Time Objective)** — *how long may we be down?* Also a duration: the time from failure to restored service. A single monolithic archive restores slowly; hardlink snapshots (section 3) restore by revealing a directory; a replica restores in seconds because it was never down.

> [!tip]
> **Write your RPO and RTO down before choosing tools.** "Backups nightly, restore tested monthly, acceptable loss one day, acceptable downtime one hour" chooses the technology for you. Without the two numbers, every backup debate is taste pretending to be engineering.

## 2. Live databases cannot be copied with cp

Here is the trap that invalidates more homelab backups than disk failure does. A running database — SQLite with its write-ahead log, PostgreSQL mid-transaction, CouchDB appending its compaction — is a set of files *in motion*: the header says one thing, the WAL says another, an OS page cache holds writes not yet flushed. `cp` or `tar`ing those files from the filesystem captures a **torn image**: pages from different instants assembled into a file that may open cleanly and contain quietly wrong data, or fail checksums weeks later at restore time. The copy looks successful. The corruption is the backup's.

The fix is never "stop the world and copy" (downtime you cannot afford) but **online backup APIs** — mechanisms designed to produce a consistent snapshot while writes continue:

- **SQLite's `.backup` command** (CLI) asks the database itself for a transactionally consistent copy: `sqlite3 app.db ".backup app-backup.db"`. The database library coordinates with its own WAL/journal, so the result is a file that is internally consistent at a single instant — even while the live database keeps serving writes.
- **SQLCipher** (SQLite with transparent encryption) adds one separation that matters enormously: **the key is not in the database file.** Opening with the key (`sqlcipher app.db` then entering it, or `--key`/`PRAGMA key`) and running `.backup` produces an *encrypted* backup file that is useless without the key, and the **decrypted key material can be exportable separately** (the `.dbkey` command in the SQLCipher CLI prints the raw key for an open database). The professional habit: back up the encrypted file *and* store the key separately, in a place that survives the host — an encrypted backup whose key lived only on the dead disk is a very durable way to lose data permanently.
- **PostgreSQL's `pg_dump`** emits a logical dump (SQL statements reconstructing schema and data) from a consistent snapshot, without stopping the server; the physical counterpart, `pg_basebackup`, copies the cluster at file level using the server's own backup mode. Logical dumps are portable across versions and architectures; physical backups restore faster and larger.

> [!warning]
> **Test the restore, not the backup.** A backup job's exit code proves a copy was *attempted*. Only a restore — into a scratch location, opened, row-counted, checksum-compared — proves the copy was *good*. Schedule restore drills the way you schedule the backups themselves; chapter 06's monitoring can verify "a restore drill succeeded this month" long after it stops being able to verify the backup job's optimism.

## 3. Hardlink snapshots: rsync, cp -al, and why `--inplace` is forbidden

For filesystem-shaped data (photos, documents, a service's `/srv` tree), the elegant local scheme is a **directory of dated snapshots** sharing unchanged files through **hardlinks**. A hardlink is a second name for the same inode: two directory entries, one body of bytes. The recipe:

```bash
# Take today's snapshot of /srv/app/data into a dated tree, sharing unchanged files
rsync -a --link-dest=/mnt/backup/snapshots/app.prev /srv/app/data/ /mnt/backup/snapshots/app.2026-12-15/
# …or, for a pure local copy of an existing snapshot tree:
cp -al /mnt/backup/snapshots/app.prev /mnt/backup/snapshots/app.2026-12-15
```

`cp -al` ("archive, link") copies the tree structure but hardlinks every file instead of duplicating bytes: yesterday's snapshot and today's share every unchanged file's inode, so a new snapshot costs only the *changed* files' space. Storage economics that would otherwise demand a full copy per day collapse to the daily delta. Deleting an old snapshot merely removes names; the bytes survive until the last link goes.

Against this stands the **tarball**: one compressed archive per snapshot. Tarballs are genuinely good at archival (one file to move off-site, compression on cold data) and genuinely bad at operations: restoring means unpacking the whole monolith to recover one file, verifying means re-reading the whole archive, and storage cost is full-size per snapshot unless you layer incremental formats on top. Hardlink snapshots invert those: restore is `ls` and `cp` of exactly what you need, verification is `rsync --dry-run` against the source, and the cost is directories of names. Many real setups use both — hardlinks for fast local history, periodic tarballs (or their cloud equivalents) for the off-site copy the 3-2-1 rule demands.

> [!warning]
> **Never update a hardlinked tree with `rsync --inplace`.** `--inplace` overwrites the destination file's bytes *through its inode* — and every other snapshot hardlinked to that inode changes too. One well-meant incremental sync makes *every historical snapshot contain today's file*, silently destroying the history you built the scheme for. Plain `rsync` (create-new-then-rename semantics per file) breaks the link when writing the *new* destination, which is exactly the behaviour hardlink snapshots require. The same chapter-03 inode lesson, now with backup-shaped consequences: **modifying through a shared inode modifies every name that shares it.**

```mermaid
flowchart LR
    classDef snap fill:#dbeafe,stroke:#2563eb
    classDef live fill:#dcfce7,stroke:#15803d
    classDef bad fill:#fee2e2,stroke:#b91c1c

    SRC["Live source<br/>/srv/app/data"]
    S1["Snapshot Mon<br/>changed files copied<br/>unchanged files hardlinked"]
    S2["Snapshot Tue<br/>shares Mon inodes"]
    S3["Snapshot Wed<br/>shares Mon and Tue inodes"]

    SRC -->|"rsync --link-dest"| S1
    S1 -->|"cp -al"| S2
    S2 -->|"cp -al"| S3
    SRC -.->|"rsync --inplace: FORBIDDEN<br/>rewrites shared inodes"| S2

    class SRC live
    class S1,S2,S3 snap
```

## 4. CouchDB sync: revisions are the data model

A **document database** such as CouchDB stores JSON documents and synchronises them between peers — a phone, a laptop, a server — without a central arbiter. To reason about it you need its one core idea: **every version of every document is identified by a revision (`_rev`)**, an opaque token of the form `<generation>-<hash>`. Edits do not overwrite; each write creates a new revision whose parentage is known. Replication between two CouchDBs is then the exchange of revision histories — via the **`_changes` feed** (a log of every update, in order) and **`_bulk_get`** (fetch many specific revisions in one request) — until both sides hold the same revision tree for every document.

Two kinds of "delete" exist, and confusing them is expensive:

- **Soft delete (`deleted: true`)** — writing the document with the field `deleted` set to true. It is just another revision: applications that read the document see a flagged record and can choose to hide it. The document body remains, in everyone's databases, until someone compacts or purges. This is the right tool for *application-level* deletion ("the user trashed this note") where the record may legitimately be resurrected or audited.
- **Hard delete (`_deleted: true` tombstone)** — CouchDB's native deletion. The write replaces the document with a **tombstone**: a stub revision carrying no body, whose existence propagates through replication so every peer deletes its copy on receipt. The content is gone from the replicating population as soon as the tombstone has synced everywhere (local remnants may linger until compaction, but no new replica will resurrect them from a peer that has the tombstone).

**Conflicts** are the inevitable consequence of offline editing: two devices change the same document while disconnected, producing two leaf revisions that neither has seen. CouchDB does not merge JSON for you — it keeps *both* leaves, picks a deterministic **winning revision** (by generation depth and hash ordering) for normal reads, and retains the loser as a conflict. Resolution is an application act: read the conflicted document, merge or choose, write a new revision that supersedes both, and delete the losing leaf explicitly. Unresolved conflicts accumulate silently — a synced vault with hundreds of conflicts is not synchronised, it is forked.

**Bulk writes need the remote lock.** When a batch job rewrites hundreds of documents on a server that devices are actively syncing against, the devices' in-flight replications interleave with the batch: a device replicates a half-written state, or its own queued change collides with the batch's newer revision, and the conflict count explodes. The operational answer is a **remote lock**: pause device syncing (`lock-remote`), perform the batched writes and one clean sync, then release the lock (`unlock-remote`) so devices resume against a consistent state. A 234-document conflict incident is the historical price of learning this in production. The rule generalises beyond CouchDB: *any* synchronising store needs a quiesce point around bulk mutation.

```mermaid
flowchart TB
    classDef dev fill:#dbeafe,stroke:#2563eb
    classDef db fill:#fef9c3,stroke:#a16207
    classDef lock fill:#fee2e2,stroke:#b91c1c

    P["Phone<br/>edits offline: rev 3-aaa"]
    L["Laptop<br/>edits offline: rev 3-bbb"]
    DB[("Server CouchDB<br/>revision tree")]
    P -->|"replication: _changes + _bulk_get"| DB
    L -->|"replication"| DB
    DB -->|"winner served on reads<br/>loser kept as conflict"| P
    DB --> L
    LOCK["Remote lock during bulk writes<br/>devices pause, batch runs, one sync, unlock"]

    class P,L dev
    class DB db
    class LOCK lock
```

## 5. Finding text again: BM25 keywords versus vector embeddings

Durable, synced data still has to be *findable*. Two search families compete, with very different resource appetites:

- **Local full-text search (BM25)** ranks documents by keyword term frequency and saturation — the classic inverted-index algorithm. It runs entirely on your machine, needs no model download, indexes quickly, and answers "find the notes mentioning `fsck`" exactly as reliably as it did twenty years ago. It cannot find "the note about the boot failure" if that note never uses the word you typed.
- **Dense vector embeddings + reranker** embed text (and the query) into high-dimensional vectors via a neural model, search by *semantic* nearness — cosine distance in embedding space retrieves passages about boot failures for a query about startup problems — and then a **reranker** model re-scores the top candidates more carefully. The cost is memory, honestly stated: the embedding model, the index of vectors (which grows with corpus size), and a reranker each claim RAM/codepage permanently, and on a small host the sum routinely exceeds what is available beside your actual services. Semantic search is a *bigger machine* decision, not a free upgrade.

| Property | BM25 keyword search | Embeddings + reranker |
|---|---|---|
| Finds | Exact terms, names, codes, error strings | Concepts, paraphrases, questions |
| RAM cost | Index only; modest | Models + vector index; large and resident |
| Runs | Fully local, offline | Local if self-hosted; heavier to run well |
| Failure look | Misses synonyms | Misses exact rare terms; plausible-but-wrong ranking |
| Self-hosting fit | Excellent default | When semantic recall justifies the resident RAM |

> [!important]
> **Most operational searching is identifier searching** — error strings, hostnames, script names, a date, a port. That is BM25's home ground, and it costs almost nothing to run. Reach for embeddings when the corpus is natural-language prose you query by *meaning*; do not pay resident-model RAM to make `grep`-shaped questions slower and fuzzier.

## Key takeaways

1. 3-2-1: three copies, two media, one off-site. RPO bounds acceptable data loss (and sets backup frequency); RTO bounds acceptable downtime (and sets restore mechanics). A tested restore is the only proof a backup works.
2. Live databases cannot be `cp`/`tar`-copied — torn, WAL-inconsistent files result. Use the database's own online mechanisms: SQLite `.backup`, SQLCipher `.backup` with the key stored *separately* (exportable via `.dbkey`), PostgreSQL `pg_dump`/`pg_basebackup`.
3. Hardlink snapshot trees (`rsync --link-dest`, `cp -al`) cost only the daily delta and restore by browsing; tarballs are compact archives with monolithic restore. Never `rsync --inplace` into a hardlinked tree: it rewrites the shared inode in *every* snapshot.
4. CouchDB versions documents by `_rev`; replication exchanges revision trees via `_changes` and `_bulk_get`. Soft delete (`deleted: true`) flags a living revision; hard delete writes a `_deleted` tombstone that propagates and removes the body everywhere. Offline divergent edits become conflicts with a deterministic winner — resolution is the application's job.
5. Bulk writes against a syncing store require a remote lock: pause devices, batch, sync once, unlock — interleaved replication otherwise manufactures conflicts wholesale.
6. BM25 keyword search is cheap, local and exact for operational text; dense embeddings with a reranker buy semantic recall at resident-model RAM cost. Choose by query shape, not fashion.

## Test yourself

1. **Your backups are nightly, on the same disk as the originals. Which parts of 3-2-1 are violated, and what two numbers should you set first?**
   ✅ Violates 2-media and 1-off-site (same disk is one medium, on-site). Set RPO (acceptable loss — nightly implies ≤24 h) and RTO (acceptable downtime), then choose frequency and restore method to meet them.

2. **A `tar` of a running SQLite database restores to a file that opens but contains torn rows. Why, and what is the correct method?**
   ✅ `cp`/`tar` captured pages from different instants across the WAL/journal — a torn image. Use SQLite's online `.backup`, which coordinates with the database for a transactionally consistent copy.

3. **Yesterday's hardlinked snapshot suddenly shows today's version of a changed file. What command most likely caused it?**
   ✅ `rsync --inplace` against the snapshot tree — it overwrote bytes through the shared inode, so every snapshot linking that inode changed. Plain rsync (no `--inplace`) breaks the link per-file instead.

4. **A document was deleted on the server with `_deleted: true`, and a phone that was offline resurrects it on reconnect. What went wrong conceptually?**
   ✅ The tombstone had not reached the phone before it replicated its older live revision back — without the tombstone in the phone's revision tree, both leaves exist and the stale one can win. Deletion is only complete once the tombstone has propagated to all replicas.

5. **Why run a remote lock around a 500-document bulk rewrite instead of just letting devices sync throughout?**
   ✅ Interleaved replication lets devices sync half-written state and collide their queued edits with the batch's revisions, manufacturing conflicts wholesale. Lock, batch, one sync, unlock gives devices a single consistent transition.

Next chapter: [[Self-Hosting/06_Observability_Monitoring_and_Alerting|06 — Observability, monitoring and alerting]] closes the stack at Layer 5 — the three distinct jobs of metrics, alerting and synthetic checks, push versus pull telemetry, and the anti-spam engineering (debounce, hysteresis, cooldowns, suppression) that decides whether your monitoring is a trusted colleague or a muted channel — including why all of it, on a single host, still is not high availability.
