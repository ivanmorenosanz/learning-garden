---
tags: [git, vcs, learning]
created: 2026-10-13
updated: 2026-12-15
source: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
---

# 01 — Snapshots & Three States

> Up: [[DevOps/Git/Git|Git index]] · Next: [[DevOps/Git/02_Backend_Objects_Refs|02 — Backend: objects & refs]]

## 1. Snapshots, Not Diffs

Legacy version control systems (CVS, Subversion, Perforce) store each revision as a list of line-by-line deltas against an initial base file.

**Git stores a complete snapshot of every tracked file on every commit:**
- When you commit, Git hashes the contents of modified files into new `blob` objects, writes a `tree` object recording the directory hierarchy, and links the new `commit` to its parent commit.
- Any file that did **not** change is **not duplicated** — the new commit's `tree` simply points to the existing `blob` hash from the previous commit (see [[DevOps/Git/02_Backend_Objects_Refs#1. The Four Object Types in `.git/objects/`|02 — Objects]]).
- **Why this matters:** Switching branches, comparing any two historical versions, or inspecting a commit from 3 years ago is an $O(1)$ snapshot lookup, never "replay 4,000 sequential diffs."

---

## 2. The Three States & Three Trees

Every tracked file in a Git repository lives across **three local trees**, and knowing which tree each command reads or writes is the key to mastering Git:

```mermaid
flowchart LR
    WT["1. Working Tree<br/>(Files on disk you edit)"]
    IDX["2. Index / Staging Area<br/>(.git/index — Proposed next commit)"]
    HEAD["3. HEAD (Object Database)<br/>(Last commit on current branch)"]

    WT -->|"git add <file><br/>(or git add -p)"| IDX
    IDX -->|"git commit"| HEAD
    HEAD -->|"git restore --staged <file><br/>(Unstage)"| IDX
    IDX -->|"git restore <file><br/>(Discard unstaged edits)"| WT
    WT <-->|"git diff<br/>(Unstaged changes)"| IDX
    IDX <-->|"git diff --staged<br/>(What WILL be committed)"| HEAD
    WT <-->|"git diff HEAD<br/>(All uncommitted changes)"| HEAD
```

| State | Where It Lives | Meaning |
|---|---|---|
| **1. Modified (Unstaged)** | **Working Tree** (your normal filesystem directory) | You edited the file on disk, but haven't told Git to include that edit in the next commit yet. |
| **2. Staged** | **Index / Staging Area** (`.git/index` binary file) | Marked via `git add` to go into the very next commit snapshot. Allows crafting clean, atomic commits (`git add -p` stages individual hunks inside a file while leaving debug lines unstaged!). |
| **3. Committed** | **`.git/objects/`** database (pointed to by `HEAD` → current branch) | Permanently snapshotted and content-hashed in local history. |

*(Plus a fourth state outside Git's tracking: **Untracked** — a new file in the working tree that is neither in `HEAD`, nor in the Index, nor matched by `.gitignore`.)*

---

## 3. What `git diff` Commands Actually Compare

| Command | Left Side | Right Side | Question It Answers |
|---|---|---|---|
| `git diff` | **Index** | **Working Tree** | *"What have I edited on disk since my last `git add`?"* *(Note: If you staged everything, `git diff` outputs nothing!)* |
| `git diff --staged` *(or `--cached`)* | **`HEAD`** | **Index** | *"What exact changes are staged and will go into my next `git commit`?"* |
| `git diff HEAD` | **`HEAD`** | **Working Tree** | *"What is the total difference (staged + unstaged) between the last commit and my files on disk?"* |
| `git diff main..feat` | Tip of `main` | Tip of `feat` | *"How do the snapshots at the tips of these two branches differ?"* |
| `git diff main...feat` *(3 dots!)* | **Merge-base** of `main` & `feat` | Tip of `feat` | *"What changes has `feat` introduced since it branched off `main`?"* (What a Pull Request diff shows!) |

---

## 4. Commit Anatomy

A commit object is a tiny text record (~250 bytes) containing:
1. **`tree <hash>`** — Pointer to the root directory snapshot of the project at that commit.
2. **`parent <hash>`** — Zero parents for the initial root commit; **one** parent for normal commits; **two (or more)** parents for a merge commit.
3. **`author`** & **`committer`** — Name, email, and Unix timestamp + timezone (`author` = who wrote the patch; `committer` = who applied/rebased it).
4. **Commit message** — Subject line + blank line + explanatory body.

Because the commit's SHA hash is computed over **all four fields above** (including its parent's SHA hash!), changing a commit message, changing a timestamp, or rebasing onto a different parent **always produces a brand-new commit hash**.

## Takeaways

1. Nothing is safe in Git's object database until it is **committed** (or stashed); staging with `git add -p` lets you separate clean logical commits from messy work-in-progress.
2. `HEAD~1`, `HEAD~2` walk first-parent links backward — the foundation of the undo ladder in [[DevOps/Git/05_Commands_Daily_Workflows#4. The Undo Ladder (Pick by Blast Radius)|05 — Undo ladder]].
3. Untracked files are ignored by default during `git stash` (unless you pass `-u`) and `git restore` — always check `git status` before switching context.
