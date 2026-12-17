---
tags: [git, vcs, devops, learning]
created: 2026-10-13
updated: 2026-12-15
source:
  - https://git-scm.com/book/en/v2
---

# Git — Internals, Branching & Daily Workflows

> Up: [[DevOps/DevOps|DevOps Hub]] · Practice plan: [[DevOps/Git/06_Learning_Schedule|06 — Learning Schedule]]

Distributed version control system (DVCS): every clone carries the **complete repository history and object database** locally, so almost every operation (`diff`, `log`, `branch`, `commit`, `merge`, `rebase`, `bisect`) runs offline in milliseconds. Network access is needed only when synchronizing objects with a remote (`fetch`, `pull`, `push`).

---

## Core Idea in 60 Seconds

Git is a **content-addressed filesystem** that stores **snapshots, not diffs**:
1. Every version of a file is hashed (`SHA-1` / `SHA-256`) and stored once as an immutable **`blob`** object.
2. Every commit points to one **`tree`** object (the full directory snapshot at that moment) plus its parent commit(s). If a file didn't change between Commit A and Commit B, Commit B's tree simply points to the exact same `blob` hash (**zero duplication**).
3. A **branch** (`refs/heads/main`) is nothing more than a **41-byte file containing one commit hash** that advances automatically when you commit — which is why creating, switching, and merging branches is instantaneous.

```mermaid
flowchart LR
    HEAD["HEAD<br/>(ref: refs/heads/main)"] --> BR["Branch: main<br/>(a4f92c...)"]
    BR --> C2["Commit C2 (a4f92c)<br/>Parent: C1"]
    C2 --> C1["Commit C1 (7b31e0)<br/>Root Commit"]
    C2 --> T2["Tree (Snapshot 2)"]
    C1 --> T1["Tree (Snapshot 1)"]
    T2 --> B1_New["Blob: app.ps1 (v2)"]
    T2 --> B2["Blob: README.md (v1)<br/>(Reused pointer!)"]
    T1 --> B1_Old["Blob: app.ps1 (v1)"]
    T1 --> B2
```

---

## Learning Path in This Folder

| # | Note | Question It Answers |
|---|---|---|
| 01 | [[DevOps/Git/01_Snapshots_Three_States\|01 — Snapshots & three states]] | Where does my change live right now (Working Tree, Index, or `HEAD`), and what do `git diff` variants actually compare? |
| 02 | [[DevOps/Git/02_Backend_Objects_Refs\|02 — Backend: objects, refs & reflog]] | What is stored inside `.git/objects/` and `.git/refs/`, and how does `git reflog` rescue "deleted" commits? |
| 03 | [[DevOps/Git/03_Branching_Merge_Rebase\|03 — Branching, merge & rebase]] | How do Fast-Forward Merge, 3-Way Merge, Rebase, and Squash differ, and when is rewriting history forbidden? |
| 04 | [[DevOps/Git/04_Remotes_Distributed_Workflows\|04 — Remotes & distributed workflows]] | How do `fetch`, `pull --rebase`, `push --force-with-lease`, and remote-tracking branches (`origin/main`) work? |
| 05 | [[DevOps/Git/05_Commands_Daily_Workflows\|05 — Commands, daily loop & undo ladder]] | What do I run every day, and which undo command (`restore`, `reset --soft/--mixed/--hard`, `revert`, `reflog`) matches my blast radius? |
| 06 | [[DevOps/Git/06_Learning_Schedule\|06 — 2-week hands-on learning schedule]] | How do I practice all of this safely in a scratch repo in 10 focused sessions? |

## Conventions Used in This Track

- `main` is the default branch name; `origin` is the default remote name.
- Commands use modern Git (`git switch` and `git restore` introduced in Git 2.23 to split the overloaded `git checkout` command into clear branch-switching vs. file-restoring verbs).
- "Rewrite history" always means **commit hashes change** — only do it on unpublished local work ([[DevOps/Git/03_Branching_Merge_Rebase#4. The Golden Rule of Rebasing|03 golden rule]]).
