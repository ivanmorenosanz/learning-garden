---
tags: [git, vcs, commands, cheat-sheet, learning]
created: 2026-10-13
updated: 2026-12-17
source: https://git-scm.com/docs
---

# 05 — Commands, Daily Workflows & Undo Ladder

> Up: [[DevOps/Git/Git|Git index]] · Previous: [[DevOps/Git/04_Remotes_Distributed_Workflows|04 — Remotes & distributed workflows]] · Next: [[DevOps/Git/06_Learning_Schedule|06 — Learning schedule]]

## 1. Recommended First-Time Global Config

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase true           # Pull replays local commits cleanly instead of merge bubbles
git config --global push.autoSetupRemote true  # First 'git push' automatically sets upstream (-u)
git config --global fetch.prune true           # Automatically clean up deleted remote-tracking branches
git config --global rerere.enabled true        # Reuse Recorded Resolution: remembers how you fixed conflicts!
```

---

## 2. The Daily Engineering Loop

```bash
git status --short                     # 1. Where do I stand? (M = modified, A = staged, ?? = untracked)
git fetch                              # 2. What changed upstream on origin?
git log --oneline --graph --all -15    # 3. Inspect commit graph across local & remote branches
git add -p                             # 4. Stage deliberately, hunk by hunk (review every line!)
git diff --staged                      # 5. Verify exact staged diff before committing
git commit -m "Component: concise what and why"
git push                               # 6. Push to remote
```

---

## 3. Inspecting History & Finding When a Bug Entered

```bash
git log --oneline --graph --decorate -20
git show <commit>                        # Show commit message + full patch of one commit
git diff <a>..<b>                        # Compare snapshots of any two commits/branches
git blame -w -C -L 10,30 <file>          # Who last modified lines 10-30 (-w ignores whitespace, -C tracks moves)
git log -S "FEATURE_FLAG" --oneline -p    # "Pickaxe" search: find every commit that added or removed this string!
git log -G "regex_pattern" --oneline     # Find every commit whose diff matches a regex
git log --follow -- <file>               # Follow a file's history across renames
```

---

## 4. The Undo Ladder (Pick by Blast Radius)

| Situation | Command | What Moves (`HEAD` / Index / Working Tree) | Safe on Pushed Commits? |
|---|---|---|---|
| **1. Discard unstaged local edits in a file** | `git restore <file>` | Overwrites Working Tree from Index (**destroys unstaged edits!**) | Yes (local only) |
| **2. Unstage a file (keep edits on disk)** | `git restore --staged <file>` | Resets Index entry back to `HEAD`; keeps Working Tree intact | Yes (local only) |
| **3. Fix message or add forgotten file to last commit** | `git commit --amend` | Replaces `HEAD` commit with a new SHA hash | **No** (unpushed only) |
| **4. Undo last commit, keep changes staged** | `git reset --soft HEAD~1` | Moves branch pointer (`HEAD`) back 1 commit; Index & Working Tree untouched | **No** (unpushed only) |
| **5. Undo last commit, keep changes unstaged on disk** | `git reset --mixed HEAD~1` *(default)* | Moves `HEAD` back + resets Index; keeps your edits in the Working Tree | **No** (unpushed only) |
| **6. Nuke uncommitted changes & commits back to ref** | `git reset --hard <ref>` | Resets `HEAD`, Index, **and Working Tree** (**destroys uncommitted work!**) | **No** (unpushed only) |
| **7. Undo a commit that is ALREADY pushed** | **`git revert <commit>`** | Creates a **new inverse commit** that reverses `<commit>` without rewriting history | **Yes! (Safe for `main`)** |
| **8. Rescue commits lost after a bad `reset --hard` or `rebase`** | `git reflog` → `git switch -c rescue <hash>` | Recovers any committed snapshot from the 90-day local reflog journal | Yes |

---

## 5. Stashing, Bisecting, Cherry-Picking & Worktrees

- **Stash dirty work temporarily:**
  ```bash
  git stash push -u -m "wip: refactoring parser"   # -u includes untracked files!
  git stash list
  git stash pop                                    # Re-apply and drop from stash stack
  ```
- **Binary-search history to pinpoint the exact commit that broke a test (`git bisect`):**
  ```bash
  git bisect start
  git bisect bad HEAD          # Current commit is broken
  git bisect good v1.2.0       # Tag v1.2.0 was working -> Git checks out the midpoint automatically!
  # Test each midpoint and run 'git bisect good' or 'git bisect bad' until Git prints the culprit commit
  git bisect reset             # Return to original branch
  ```
- **Copy one specific commit onto your current branch:** `git cherry-pick <commit-hash>`
- **Check out a second branch simultaneously in a sibling folder (no stashing needed!):**
  ```bash
  git worktree add ../hotfix-review origin/main
  ```

Next: [[DevOps/Git/06_Learning_Schedule|06 — Learning schedule]]
