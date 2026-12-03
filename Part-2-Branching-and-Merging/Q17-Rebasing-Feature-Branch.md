# Question 17 – Rebasing a Feature onto the Latest main

**Level**: Hard

## Problem Statement

Naveen created `feature/profile` from `main` two days ago. Since then, teammates have added two new commits to `main`. The team policy says every feature branch must be rebased onto the latest `main` before it is merged, so that the final history stays linear. The `feature/profile` branch has not been pushed anywhere.

## Repository State

**Commit history**

| Branch | Commits (oldest to newest) |
|--------|---------------------------|
| main | C1, C2, C3, C4 |
| feature/profile | C1, C2, P1, P2 |

## Task

Write the Git commands to:
1. Switch to `feature/profile` and rebase it onto `main`.
2. Display the one-line history to confirm that P1 and P2 now sit after C4.
3. Switch to `main` and merge `feature/profile` with a fast-forward.

## Solution

### Commands

```bash
# Step 1: Switch to feature/profile and rebase onto main
git checkout feature/profile
git rebase main

# Step 2: Display the history to confirm P1 and P2 are after C4
git log --oneline

# Step 3: Switch to main and fast-forward merge
git checkout main
git merge --ff-only feature/profile
```

## Expected Output

After rebasing:
```
Successfully rebased and updated refs/heads/feature/profile.
```

After `git log --oneline` (on `feature/profile`):
```
b4c5d6e (HEAD -> feature/profile) P2: Add profile picture upload
a3b4c5d P1: Add user profile page
9f8e7d6 (main) C4: Update authentication module
8e7f6a5 C3: Add password reset
7d6e5f4 C2: Add user registration
6c5d4e3 C1: Initial commit
```

P1 and P2 are rebased copies sitting after C4.

After fast-forward merge on main:
```
Updating 9f8e7d6..b4c5d6e
Fast-forward
 profile.html | 55 +++++++++++++++++++++++++++++++++++
 profile.py   | 72 +++++++++++++++++++++++++++++++++++++++++++++
 2 files changed, 127 insertions(+)
```

After final `git log --oneline` on main:
```
b4c5d6e (HEAD -> main, feature/profile) P2: Add profile picture upload
a3b4c5d P1: Add user profile page
9f8e7d6 C4: Update authentication module
8e7f6a5 C3: Add password reset
7d6e5f4 C2: Add user registration
6c5d4e3 C1: Initial commit
```

A single straight line: C1, C2, C3, C4, P1, P2.

## Explanation

- **`git checkout feature/profile`**: Switches to the feature branch that needs to be rebased.
- **`git rebase main`**: Takes the commits unique to `feature/profile` (P1, P2) and replays them on top of the latest commit in `main` (C4). This creates new commit copies with updated hashes.
- **`git checkout main` + `git merge --ff-only feature/profile`**: Since the rebased `feature/profile` is now directly ahead of `main`, the merge is a simple fast-forward (just moving the pointer). `--ff-only` ensures no merge commit is created.

## How Rebase Works Internally

```
Before rebase:
       C3 ← C4  (main)
      /
C1 ← C2
      \
       P1 ← P2  (feature/profile)

After rebase:
C1 ← C2 ← C3 ← C4 ← P1' ← P2'  (feature/profile)
                  ↑
                 (main)

(P1' and P2' are new commits with the same changes but different hashes)
```

## Key Concepts

- **Rebase**: Moves commits from the feature branch and replays them on top of another branch, creating new commit hashes
- **Linear History**: Rebase produces a clean, straight-line history without merge commits
- **Local-Only Rule**: Rebasing is safe only on branches that have NOT been pushed to a shared remote (see Q19 for the reason)
- **New Commit Hashes**: After rebasing, P1 and P2 become P1' and P2' — new commits with the same content but different parent commits and therefore different SHAs
- **Fast-Forward After Rebase**: Since `feature/profile` is now directly ahead of `main`, the merge is always a fast-forward — keeping history perfectly linear
