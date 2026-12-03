# Question 12 – Renaming and Cleaning Up Branches

**Level**: Easy

## Problem Statement

A developer created a branch named `featur/login` by mistake, and it contains the login work. Another branch, `feature/signup`, was merged into `main` last week and is no longer needed. Both exist locally, and `feature/signup` was also pushed to `origin`.

## Repository State

**Branches**

| Branch | State |
|--------|-------|
| featur/login | Misspelled name, work in progress |
| feature/signup | Already merged into main, also on origin |
| main | Stable |

## Task

Write the Git commands to:
1. Rename `featur/login` to `feature/login`.
2. Delete the local branch `feature/signup` safely (only if it is fully merged).
3. Delete `feature/signup` from the remote repository `origin`.

## Solution

### Commands

```bash
# Rename the misspelled branch locally
git branch -m featur/login feature/login

# Delete the merged local branch safely
git branch -d feature/signup

# Delete the branch from the remote origin
git push origin --delete feature/signup
```

## Expected Output

After renaming:
```
(no output on success)
```

After deleting local branch:
```
Deleted branch feature/signup (was 3a4b5c6).
```

After deleting remote branch:
```
To https://github.com/team/project.git
 - [deleted]         feature/signup
```

## Explanation

- **`git branch -m featur/login feature/login`**: Renames the branch from the misspelled `featur/login` to the correct `feature/login`. The `-m` flag stands for "move/rename". This works even when you are not on that branch.
- **`git branch -d feature/signup`**: Deletes the local `feature/signup` branch safely. The lowercase `-d` only allows deletion if the branch is fully merged into the current branch (main). If it were not merged, Git would refuse with an error. Use `-D` (uppercase) to force-delete an unmerged branch.
- **`git push origin --delete feature/signup`**: Deletes the branch from the remote repository. This tells `origin` to remove the named branch.

## Key Concepts

- **`-m` (rename)**: Renames a local branch; `git branch -m <oldname> <newname>`
- **`-d` (safe delete)**: Deletes a local branch only if it's merged; prevents accidental loss of unmerged work
- **`-D` (force delete)**: Deletes a branch even if unmerged (use carefully)
- **Deleting Remote Branch**: `git push origin --delete <branchname>` removes a branch from the remote
- **Alternative remote delete syntax**: `git push origin :<branchname>` (older syntax, still works)

## Alternative Syntax

```bash
# Alternative for deleting remote branch (older syntax)
git push origin :feature/signup
```

## Verification

```bash
# Confirm local branches
git branch

# Confirm remote branches
git branch -r
```

Expected output of `git branch`:
```
  feature/login
* main
```

Expected output of `git branch -r`:
```
  origin/main
```
