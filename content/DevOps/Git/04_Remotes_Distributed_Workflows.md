---
tags: [git, vcs, remotes, workflows, learning]
created: 2026-10-13
updated: 2026-12-15
source: https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches
---

# 04 — Remotes & Distributed Workflows

> Up: [[DevOps/Git/Git|Git index]] · Previous: [[DevOps/Git/03_Branching_Merge_Rebase|03 — Branching, merge & rebase]] · Next: [[DevOps/Git/05_Commands_Daily_Workflows|05 — Commands & daily workflows]]

## 1. The Distributed Model & Remote-Tracking Refs

In Git, there is no technically privileged "central server" — a **remote (`origin`)** is simply another copy of the repository hosted on GitHub/GitLab/Azure DevOps that your team agrees to treat as the shared source of truth.

To keep network operations explicit, Git maintains **two separate pointers** for every shared branch:
1. **`refs/heads/main` (your local `main` branch):** Moves when **you** commit, merge, or rebase locally.
2. **`refs/remotes/origin/main` (remote-tracking ref):** A read-only local bookmark remembering where `origin`'s `main` branch pointed the last time you communicated over the network.

```mermaid
flowchart LR
    REM["Remote Repository (origin)<br/>Branch: main (C4)"]
    RTR["Local Remote-Tracking Ref<br/>origin/main (Updated by git fetch)"]
    LOC["Local Working Branch<br/>main (Your local commits)"]

    REM -->|"1. git fetch origin<br/>(Safe! Downloads objects & moves origin/main)"| RTR
    RTR -->|"2. git rebase origin/main<br/>(or git merge origin/main)"| LOC
    LOC -->|"3. git push origin main<br/>(Uploads new objects & advances remote)"| REM
```

| Command | What It Actually Does | Safe to Run Anytime? |
|---|---|---|
| **`git fetch origin`** | Downloads new objects from `origin` and updates `origin/*` remote-tracking refs. **Never touches your working tree or local branches.** | **100% Yes** |
| **`git pull`** | Shorthand for `git fetch` + **`git merge origin/<branch>`** (creates a merge commit if both sides moved). | Modifies working tree |
| **`git pull --rebase`** | Shorthand for `git fetch` + **`git rebase origin/<branch>`** (replays your unpushed local commits cleanly on top of upstream). Set `git config --global pull.rebase true` to make this default. | Preferred daily pull |
| **`git push -u origin <branch>`** | Uploads your commits, advances `origin/<branch>`, and links your local branch to track `origin/<branch>` for `git status` ahead/behind counts. | Rejected if remote has unseen commits (fast-forward check) |

---

## 2. Team Collaboration Patterns

| Pattern | Branch Topology | Best Fit |
|---|---|---|
| **1. Trunk-Based / Short-Lived Feature Branches (GitHub Flow)** | Branch off `main` (`feat/x`) → 1–3 days of commits → `rebase` onto `origin/main` → PR review → Merge/Squash to `main` → Delete branch. `main` is always deployable. | **Best default for 90% of engineering & automation teams.** |
| **2. Centralized Trunk** | Small team commits locally and runs `git pull --rebase && git push` directly to `main` (paired with CI gates). | Small infra/ops script repos (`1–3` engineers). |
| **3. Fork & Pull Request** | Contributors have no write access to `upstream`; they push to their personal `origin` fork and open PRs to `upstream/main`. | Open-source projects or inner-source repos across org boundaries. |
| **4. Gitflow** | Long-lived `main` + `develop` + `release/*` + `hotfix/*` branches. | Legacy packaged software shipping scheduled quarterly versions in parallel. |

Next: [[DevOps/Git/05_Commands_Daily_Workflows|05 — Commands & daily workflows]]
