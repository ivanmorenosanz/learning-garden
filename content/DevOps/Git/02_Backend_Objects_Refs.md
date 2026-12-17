---
tags: [git, vcs, internals, reflog, learning]
created: 2026-10-13
updated: 2026-12-15
source: https://git-scm.com/book/en/v2/Git-Internals-Git-Objects
---

# 02 — Backend: Objects, Refs & Reflog

> Up: [[DevOps/Git/Git|Git index]] · Previous: [[DevOps/Git/01_Snapshots_Three_States|01 — Snapshots & three states]] · Next: [[DevOps/Git/03_Branching_Merge_Rebase|03 — Branching, merge & rebase]]

## 1. The Four Object Types in `.git/objects/`

Everything Git stores in its object database is one of **four immutable object types**, addressed by the cryptographic hash (`SHA-1` 40-hex chars, or `SHA-256`) of `<type> <size>\0<content>`:

```mermaid
flowchart TB
    TAG["tag object (v1.0)<br/>points to commit + tagger + message"] --> COM["commit object (a4f92c)<br/>tree: 3c8e11<br/>parent: 7b31e0<br/>author / committer / message"]
    COM --> TREE["tree object (3c8e11 — root dir)<br/>100644 blob 9f86d0  README.md<br/>040000 tree 8a12b4  src"]
    TREE --> B1["blob object (9f86d0)<br/>Raw bytes of README.md<br/>(No filename stored here!)"]
    TREE --> SUB["tree object (8a12b4 — src/)<br/>100755 blob e21c90  deploy.ps1"]
    SUB --> B2["blob object (e21c90)<br/>Raw bytes of deploy.ps1"]
```

| Object Type | What It Stores | Plumbing Command to Inspect |
|---|---|---|
| **`blob`** | Raw file bytes **only** — does **not** store the filename, directory path, or permissions! (If two files in different folders have identical bytes, they share the exact same `blob`.) | `git cat-file -p <blob-hash>` |
| **`tree`** | A directory listing mapping filenames and file modes (`100644` normal file, `100755` executable, `040000` subdirectory) to `blob` and sub-`tree` hashes. | `git cat-file -p HEAD^{tree}` |
| **`commit`** | Root `tree` hash + `parent` commit hash(es) + author/committer timestamps + commit message. | `git cat-file -p HEAD` |
| **`tag`** *(annotated)* | Target `commit` hash + tagger identity + timestamp + release notes (+ optional GPG/SSH signature). | `git cat-file -p v1.0` |

### Handy Inspection Plumbing Commands
```bash
git cat-file -t <ref-or-hash>   # Print object type: commit, tree, blob, or tag
git cat-file -p <ref-or-hash>   # Pretty-print the contents of any object
git rev-parse HEAD              # Resolve symbolic ref (HEAD, main, HEAD~2) to full 40-char SHA
```

---

## 2. Refs: Branches, Tags, `HEAD` & the Reflog Safety Net

While objects form an immutable Directed Acyclic Graph (DAG), **Refs (`.git/refs/`)** are tiny mutable files storing human-friendly pointers into that graph:

| Ref Type | Where It Lives on Disk | Behavior |
|---|---|---|
| **Local Branch** | `.git/refs/heads/<branch>` | Contains one 40-char commit hash. Advances automatically every time you commit while that branch is checked out. |
| **Remote-Tracking Branch** | `.git/refs/remotes/origin/<branch>` | Read-only bookmark remembering where `origin/<branch>` pointed the last time you ran `git fetch` / `push`. |
| **Lightweight vs. Annotated Tag** | `.git/refs/tags/<tag>` | **Lightweight (`git tag v1.0`):** Points directly to a commit hash.<br/>**Annotated (`git tag -a v1.0 -m "..."`):** Points to a full `tag` object (recommended for releases). |
| **`HEAD`** | `.git/HEAD` | Normally a **symbolic ref** (`ref: refs/heads/main`). If you check out a raw commit hash or tag (`git switch --detach v1.0`), `.git/HEAD` holds a raw SHA (**Detached HEAD** state — any commits you make won't advance a named branch unless you run `git switch -c <new-branch>`!). |
| **Reflog (`.git/logs/`)** | `.git/logs/HEAD` & `.git/logs/refs/heads/*` | Local journal recording **every single hash `HEAD` and your branches have pointed to** over the last 30–90 days. |

### How `git reflog` Rescues "Lost" Commits
Suppose you accidentally run `git reset --hard HEAD~3` and wipe out 3 commits on your branch. Because Git objects are immutable and never deleted immediately:
```bash
git reflog                        # Find the hash (e.g. a4f92c1) from before the bad reset
git switch -c rescue a4f92c1      # Or: git reset --hard a4f92c1 — all 3 commits are back!
```

---

## 3. Packfiles, Garbage Collection & Safe Network Transfer

1. **Loose Objects vs. Packfiles (`git gc`):** Every `git add` / `commit` writes loose object files under `.git/objects/ab/cdef...`. Periodically, `git gc` bundles thousands of loose objects into compressed **Packfiles (`.git/objects/pack/*.pack` + `.idx`)**, storing delta compression between versions of the same file while keeping snapshot semantics intact.
2. **Why `git fetch` Can Never Corrupt Your Work:** When you `fetch` or `push`, the client and remote compare object hashes ("want / have"), build a minimal packfile of missing objects, verify every SHA checksum on receipt, and update `refs/remotes/origin/*`. Your local working tree and `refs/heads/*` branches are never touched by `fetch`.

Next: [[DevOps/Git/03_Branching_Merge_Rebase|03 — Branching, merge & rebase]]
