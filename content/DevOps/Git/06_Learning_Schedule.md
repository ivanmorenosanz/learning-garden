---
tags: [git, vcs, study-plan, learning]
created: 2026-10-13
updated: 2026-12-15
---

# 06 — Git Learning Schedule (2 Weeks, ~30–45 min/day)

> Up: [[DevOps/Git/Git|Git index]] · Previous: [[DevOps/Git/05_Commands_Daily_Workflows|05 — Commands & daily workflows]]

Read the theory note first, then do the exercises. A scratch repo keeps experiments off real projects: `git init /tmp/git-dojo` and work there unless a day says otherwise.

## Week 1 — Everyday Git

### Day 1 — Setup & three states (read [[DevOps/Git/01_Snapshots_Three_States|01]])

- [ ] Set identity + defaults (see [[DevOps/Git/05_Commands_Daily_Workflows#1. Recommended First-Time Global Config|05 setup]]).
- [ ] In the dojo: create a file, `git add`, `git commit`. Run `git status` after each step and after editing without staging.
- [ ] Run `git diff` vs `git diff --staged` vs `git diff HEAD` on a half-staged file.
- ✅ Check: can you explain where a change lives (working tree / index / `HEAD`)?

### Day 2 — History & undo (read [[DevOps/Git/05_Commands_Daily_Workflows#4. The Undo Ladder (Pick by Blast Radius)|05 undo ladder]])

- [ ] Make 3 commits, then `git log --oneline --graph --decorate`.
- [ ] `git show HEAD`, `git blame` a file, `git log -S` for a string you added.
- [ ] Practice each undo rung on throwaway commits: `--amend`, `reset --soft`, `revert`.
- ✅ Check: which command undoes a *pushed* commit safely, and why not `reset`?

### Day 3 — Branches & merges (read [[DevOps/Git/03_Branching_Merge_Rebase|03]])

- [ ] Create a branch, commit on both it and `main`, `git merge` → observe the merge commit in `git log --graph`.
- [ ] Force a conflict (same line both sides), resolve with editor, `git add` + `git commit`. Try `git merge --abort` on a second attempt first.
- [ ] Try `git merge --ff-only` on diverged vs non-diverged branches.
- ✅ Check: fast-forward vs three-way merge — when does each happen?

### Day 4 — Rebase & stash

- [ ] On a private branch: `git rebase main`, then `git rebase -i HEAD~3` (reword one, squash two).
- [ ] `git stash push -u`, switch branches, `git stash pop`.
- [ ] Compare `git log --graph` before/after rebase; note changed hashes.
- ✅ Check: why is rebase forbidden on shared branches?

### Day 5 — Remotes (read [[DevOps/Git/04_Remotes_Distributed_Workflows|04]])

- [ ] Clone a repo with `--bare` into `/tmp/upstream.git`, push the dojo there with `-u`, clone it elsewhere.
- [ ] Commit on one clone, `git fetch` on the other: observe `origin/main` move without touching local `main`.
- [ ] Push conflict drill: commit on both clones, push second → rejected → `pull --rebase` → push.
- ✅ Check: what does `git status` "ahead/behind" compare against?

## Week 2 — Internals & Fluency

### Day 6 — Backend (read [[DevOps/Git/02_Backend_Objects_Refs|02]])

- [ ] `git cat-file -p HEAD`, `HEAD^{tree}`, a blob hash from `git rev-parse HEAD:<file>`.
- [ ] `git reflog`, `git count-objects -v`, `git gc`, then `count-objects` again.
- [ ] Delete a branch tip via `reset --hard HEAD~1`, recover it from `reflog`.
- ✅ Check: what four object types exist, and what does a ref contain?

### Day 7 — Feature-branch end to end

- [ ] `git switch -c feat/demo`, 3 commits, `rebase` onto updated `main`, review own diff (`git diff main...feat/demo`), merge, delete branch.
- [ ] Repeat with squash semantics: `git merge --squash` → single commit.
- ✅ Check: when would you choose merge vs squash?

### Day 8 — Tags, cherry-pick, bisect

- [ ] Tag `v0.1` annotated, create `hotfix` from the tag, tag `v0.1.1`.
- [ ] `git cherry-pick` one commit between branches.
- [ ] Plant a bug 5 commits back, find it with `git bisect`.
- ✅ Check: annotated vs lightweight tag?

### Day 9 — Hygiene (`.gitignore`, secrets)

- [ ] Write a `.gitignore` (secrets, data dirs, build output). Commit a file, then `git rm --cached` it after ignoring.
- [ ] Audit a real repo for accidental secrets (`git log -S "password" --oneline`, check `.env` status).
- ✅ Check: why is removing a pushed secret not enough?

### Day 10 — Capstone on your infra repo

- [ ] Branch off the infra repo, make one small real improvement (comment, README fix, ignore rule).
- [ ] Self-review the diff, merge, verify clean `git status` + `git log --graph`.
- [ ] Write down your team's convention (branch names, merge vs squash, `main` protection) as a 5-line note.
- ✅ Done when: you can do days 1–9 tasks without re-reading the commands.

## If Short on Time (Minimum Viable)

Days 1 → 3 → 5 → 10. That covers setup, branches, remotes, and one real end-to-end change — the 20% of Git used 80% of the time.
