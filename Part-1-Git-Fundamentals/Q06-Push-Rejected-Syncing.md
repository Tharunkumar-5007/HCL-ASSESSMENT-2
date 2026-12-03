# Question 6 – Push Rejected: Syncing with Teammates

**Level**: Medium

## Problem Statement

Two developers share the main branch of a payroll project. Sneha committed a change locally and ran `git push`, but Git rejected it with the error below. A teammate had already pushed new commits. Sneha wants to review what her teammate changed before combining it with her own work.

## Repository State

**Error shown after `git push`**

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'origin'
```

## Task

Write the Git commands to:
1. Download the latest remote changes without merging them yet.
2. Review the commits that exist on `origin/main` but not on the local `main`.
3. Merge the remote changes into the local main branch.
4. Push the combined result to the remote.

## Solution

### Commands

```bash
# Step 1: Fetch changes from origin without merging
git fetch origin

# Step 2: Review commits on origin/main that are not on local main
git log main..origin/main --oneline

# Step 3: Merge the fetched remote changes into local main
git merge origin/main

# Step 4: Push the combined result to the remote
git push origin main
```

## Expected Output

Fetching:
```
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/team/payroll
   a1b2c3d..e4f5g6h  main -> origin/main
```

Reviewing new commits:
```
e4f5g6h Add tax calculation for Q4
d3e4f5g Fix gross salary computation
```

After merging:
```
Merge made by the 'ort' strategy.
 payroll.py | 10 +++++++++-
 1 file changed, 9 insertions(+), 1 deletion(-)
```

After pushing:
```
Enumerating objects: 8, done.
Writing objects: 100% (4/4), 1.23 KiB | 1.23 MiB/s, done.
To https://github.com/team/payroll.git
   e4f5g6h..i7j8k9l  main -> main
```

## Explanation

- **`git fetch origin`**: Downloads all new commits, branches, and tags from the remote, but does NOT modify the working directory or local branches. This is the safe way to retrieve remote changes for review first.
- **`git log main..origin/main --oneline`**: Shows commits reachable from `origin/main` but not from `main`. This reveals exactly what the teammate pushed.
- **`git merge origin/main`**: Integrates the fetched remote commits into the local `main` branch, creating a merge commit.
- **`git push origin main`**: Pushes the merged history to GitHub. This succeeds because the local branch now contains all remote commits.

## Why Not `git pull`?

`git pull` is equivalent to `git fetch` + `git merge`, but it doesn't give you a chance to review remote changes before merging. The step-by-step approach (fetch, review, merge) is safer in team environments.

## Key Concepts

- **`git fetch` vs `git pull`**: Fetch downloads changes without merging; pull fetches and merges in one step
- **Push Rejection**: Git rejects a push when the remote has commits the local branch doesn't have — to prevent overwriting others' work
- **`main..origin/main`**: The double-dot range shows commits in `origin/main` that are not in `main`
- **Non-fast-forward Push**: After merging remote changes, the push succeeds because the local branch contains all remote history
