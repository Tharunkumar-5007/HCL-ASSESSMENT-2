# Question 19 – Merge or Rebase on a Shared Branch?

**Level**: Hard

## Problem Statement

The branch `feature/api` was pushed to `origin`, and two teammates, Arun and Kavya, have already pulled it and are committing to it. Meanwhile `main` has moved ahead. The developer who started the branch suggests rebasing `feature/api` onto `main` and force-pushing, because it gives a cleaner history.

## Repository State

**Branch situation**

| Branch | Pushed? | Who is using it? |
|--------|---------|-----------------|
| feature/api | Yes | Three developers |
| main | Yes | Whole team |

## Task

1. Decide whether to merge or rebase in this situation, and justify your choice in two or three sentences.
2. Write the Git commands to bring the latest `main` into `feature/api` using your chosen approach and share the result with the team.

## Solution

### Part 1 – Merge vs Rebase Decision

**Decision: Use MERGE, not rebase.**

**Justification:**

Rebasing `feature/api` would rewrite its commit history, changing the commit hashes. Since the branch is already shared and teammates Arun and Kavya have based their work on those commits, rebasing would create divergent history. When they pull the rebased branch, Git would see it as an entirely different branch, causing confusion, duplicated commits, and difficult-to-resolve merge conflicts. Merging, on the other hand, preserves the existing history and cleanly integrates the new commits from `main` without rewriting any existing commits.

**Alternative Explanation:**

Rebase rewrites history by changing commit hashes, which is dangerous on shared branches because it breaks the history that teammates have already pulled. Merging adds a new commit on top of the existing history, so everyone's local copies remain compatible. The slight cost of a merge commit in the history is far preferable to the chaos of divergent timelines.

---

### Part 2 – Commands to Merge main into feature/api

```bash
# Switch to the shared feature branch
git checkout feature/api

# Fetch the latest changes from origin/main
git fetch origin

# Merge the latest main into feature/api
git merge origin/main

# Push the merged result to share with teammates
git push origin feature/api
```

## Expected Output

After merging:
```
Merge made by the 'ort' strategy.
 auth.py       | 23 +++++++++++++++++++++++
 middleware.py | 15 +++++++++++++++
 2 files changed, 38 insertions(+)
```

After pushing:
```
Enumerating objects: 12, done.
Writing objects: 100% (7/7), 1.45 KiB | 1.45 MiB/s, done.
To https://github.com/team/project.git
   a1b2c3d..e4f5g6h  feature/api -> feature/api
```

Arun and Kavya can now safely pull `feature/api` without any history conflicts.

## Why NOT Rebase?

If the developer had used rebase and force-push:

```bash
# WRONG APPROACH (don't do this on shared branches!)
git checkout feature/api
git rebase main
git push --force origin feature/api
```

**Result**: Arun and Kavya would face errors like:
```
! [rejected]        feature/api -> feature/api (non-fast-forward)
error: failed to push some refs
```

They would need to use `git reset --hard origin/feature/api` or complex recovery steps, potentially losing their work.

## Key Concepts

- **Shared Branch Rule**: Never rebase branches that have been pushed and are being used by others
- **History Rewriting Risk**: Rebase changes commit hashes, making the branch incompatible with existing local copies
- **Merge Preserves History**: Merging creates a new commit without changing existing ones, so shared history remains stable
- **`--force` Push Danger**: Force-pushing after a rebase overwrites the remote branch, breaking teammates' workflows
- **When to Rebase**: Only rebase on local, unpushed branches or personal branches that nobody else has pulled
- **When to Merge**: Merge when integrating changes on shared branches or bringing upstream changes into collaborative work

## Summary Table

| Scenario | Use Rebase | Use Merge |
|----------|-----------|-----------|
| Local-only feature branch, clean history desired | ✅ Yes | ❌ No |
| Shared branch being used by multiple developers | ❌ Never | ✅ Always |
| Updating local branch with remote changes | Optional | Recommended |
| Preparing feature for final integration into main | Optional (if local) | Always safe |
