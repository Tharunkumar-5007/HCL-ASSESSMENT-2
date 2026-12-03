# Question 5 – Publishing a Local Project to GitHub

**Level**: Medium

## Problem Statement

Karthik has been building a library management app on his laptop. His local repository `library-app` already has three commits on the main branch. He has now created an empty repository on GitHub at `git@github.com:karthik/library-app.git` and wants to upload his work.

## Repository State

**Local repository**

| Branch | Commits | Remote configured |
|--------|---------|-------------------|
| main | 3 | None |

## Task

Write the Git commands to:
1. Connect the local repository to the GitHub repository using the remote name `origin`.
2. Push the main branch and set it as the upstream branch, so that later `git push` and `git pull` need no extra arguments.
3. List the configured remotes to verify the connection.

## Solution

### Commands

```bash
# Add the GitHub repository as the remote named 'origin'
git remote add origin git@github.com:karthik/library-app.git

# Push the main branch and set upstream tracking
git push -u origin main

# List configured remotes with URLs
git remote -v
```

## Expected Output

Adding remote:
```
(no output on success)
```

Pushing to GitHub:
```
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (12/12), 2.45 KiB | 2.45 MiB/s, done.
Total 12 (delta 2), reused 0 (delta 0), pack-reused 0
To github.com:karthik/library-app.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Verifying remotes:
```
origin  git@github.com:karthik/library-app.git (fetch)
origin  git@github.com:karthik/library-app.git (push)
```

## Explanation

- **`git remote add origin <url>`**: Adds a new remote connection named `origin` pointing to the GitHub repository. `origin` is the conventional name for the primary remote.
- **`git push -u origin main`**: Pushes the local `main` branch to `origin` and sets it as the upstream branch. The `-u` flag (short for `--set-upstream`) creates a tracking relationship, so future `git push` and `git pull` commands know where to push/pull from.
- **`git remote -v`**: Lists all configured remotes with their URLs. The `-v` flag (verbose) shows both fetch and push URLs.

## Key Concepts

- **Remote**: A connection to a repository hosted elsewhere (e.g., on GitHub)
- **Origin**: The conventional name for the primary remote repository
- **Upstream Branch**: The remote branch that your local branch tracks. Setting upstream simplifies future push/pull operations.
- **SSH URL Format**: `git@github.com:username/repository.git` requires SSH key authentication
- **HTTPS Alternative**: Could also use `https://github.com/karthik/library-app.git` (requires username/password or token)

## Verification

```bash
# Check which remote branch your local main tracks
git branch -vv

# Output shows:
# * main a1b2c3d [origin/main] Latest commit message
```
