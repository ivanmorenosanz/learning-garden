---
tags: [git, vcs, branching, merge, rebase, learning]
created: 2026-10-13
updated: 2026-12-15
source: https://git-scm.com/book/en/v2/Git-Branching-Rebasing
---

# 03 — Branching, Merge, and Rebase

> Up: [[DevOps/Git/Git|Git index]] · Previous: [[DevOps/Git/02_Backend_Objects_Refs|02 — Backend: objects & refs]] · Next: [[DevOps/Git/04_Remotes_Distributed_Workflows|04 — Remotes & distributed workflows]]

## 1. Visual Comparison: Diverged History, Merge, and Rebase

Suppose you create a `feature` branch from Commit `C2` on `main`, and both branches receive new commits (`C3` on `main`; `F1`, `F2` on `feature`):

```mermaid
flowchart LR
    subgraph Diverged["1. Diverged Branches (Common Ancestor = C2)"]
        C1((C1)) --> C2((C2))
        C2 --> C3((C3 — main))
        C2 --> F1((F1)) --> F2((F2 — feature))
    end
```

You now have **three ways** to integrate `feature` and `main`:

```mermaid
flowchart LR
    subgraph Merge["Option A: Three-Way Merge (git switch main && git merge feature)"]
        M_C1((C1)) --> M_C2((C2)) --> M_C3((C3)) --> M_M((M — Merge Commit<br/>2 Parents: C3 & F2))
        M_C2 --> M_F1((F1)) --> M_F2((F2)) --> M_M
    end

    subgraph Rebase["Option B: Rebase + Fast-Forward (git switch feature && git rebase main)"]
        R_C1((C1)) --> R_C2((C2)) --> R_C3((C3 — main)) --> R_F1((F1' — new hash!)) --> R_F2((F2' — new hash!))
    end
```

---

## 2. Fast-Forward Merge vs. Three-Way Merge

### Fast-Forward Merge (`--ff`)
- **When it happens:** `main` has **zero new commits** since `feature` branched off (`main` is a direct ancestor of `feature`).
- **What Git does:** Simply slides the `main` branch pointer forward to match `feature`. **No new commit object is created.**
- Enforce with `git merge --ff-only` (aborts cleanly if the branches have diverged).

### Three-Way Merge (`--no-ff` or diverged branches)
- **When it happens:** Both `main` and `feature` have commits after their common ancestor (`git merge-base main feature`).
- **What Git does:** Compares **3 snapshots** (`Common Ancestor C2`, `Tip A (C3)`, `Tip B (F2)`):
  - If a file changed on only one side, Git takes that change automatically.
  - If both sides changed different parts of the same file, Git combines both edits automatically.
  - If both sides edited the **exact same lines**, Git pauses and marks a **Merge Conflict** (`<<<<<<< HEAD`, `=======`, `>>>>>>> feature`) for you to resolve, `git add <file>`, and `git commit`.
- Abort at any point and return cleanly to the pre-merge state with **`git merge --abort`**.

---

## 3. Rebase (`git rebase`) & Interactive Rebase (`git rebase -i`)

Instead of tying two diverged branches together with a 2-parent merge commit, **Rebase** picks up the commits unique to your branch (`F1`, `F2`), rewinds your branch to the current tip of `main` (`C3`), and **replays each commit one by one on top of `C3`**, creating brand-new commit objects (`F1'`, `F2'`) with **new SHA hashes**.

```bash
git switch feature
git fetch origin
git rebase origin/main     # Replay local feature commits on top of latest origin/main
git rebase -i HEAD~3       # Interactive rebase: squash, fixup, reword, reorder, or drop last 3 commits
```

### Merge vs. Rebase vs. Squash Merge: Decision Matrix

| Strategy | Resulting History Graph | Preserves | Best Used When |
|---|---|---|---|
| **Three-Way Merge (`git merge --no-ff`)** | True chronological DAG with an explicit 2-parent Merge Commit | Exact timestamps, hashes, and branch boundary | Merging a reviewed feature PR into `main` when you want explicit PR grouping |
| **Rebase + Fast-Forward (`git rebase main`)** | Clean, straight linear chain of commits | Individual logical commits without noisy merge knots (makes `git bisect` and `git log` effortless) | Keeping your local feature branch up to date with `origin/main` before/during review |
| **Squash Merge (`git merge --squash`)** | Collapses all $N$ commits of `feature` into **1 single commit** on `main` | Final clean change only (discards 15 "wip / fix typo" commits) | Merging noisy feature branches so every commit on `main` is 1 self-contained feature/fix |

---

## 4. The Golden Rule of Rebasing

> [!danger] Never Rewrite History That Others Have Pulled
> Because `git rebase` and `git commit --amend` replace existing commits with **new SHA hashes**, running `rebase` on a shared branch (`main` or a collaborative branch) forces every teammate who already pulled the old hashes into a divergent history mess.
> - **Safe to rebase:** Your own unpublished local commits, or your single-owner PR branch.
> - **When pushing a rebased private PR branch:** Always use **`git push --force-with-lease`** (never raw `--force`). `--force-with-lease` verifies that nobody else pushed a new commit to the remote branch since your last `fetch`, refusing to overwrite unseen work!

Next: [[DevOps/Git/04_Remotes_Distributed_Workflows|04 — Remotes & distributed workflows]]
