# Question 16 – Cancelling a Risky Merge

**Level**: Medium

## Problem Statement

A developer starts merging `feature/payment` into `main`, and Git reports conflicts in three files. The team lead then announces that the payment feature is not ready for release and must not be merged now. The developer has not edited any of the conflicted files.

## Repository State

**Status after the merge attempt**

| File | Status |
|------|--------|
| cart.c | Both modified (conflict) |
| payment.c | Both modified (conflict) |
| orders.c | Both modified (conflict) |

## Task

Write the Git commands to:
1. List only the files that are currently in conflict.
2. Cancel the merge and return the repository to the state it was in before the merge started.
3. Verify that the working directory is clean.

## Solution

### Commands

```bash
# Step 1: List only the files currently in conflict
git diff --name-only --diff-filter=U

# Step 2: Abort the merge and restore to pre-merge state
git merge --abort

# Step 3: Verify the working directory is clean
git status
```

## Expected Output

After `git diff --name-only --diff-filter=U`:
```
cart.c
orders.c
payment.c
```

After `git merge --abort`:
```
(no output on success — the prompt returns normally)
```

After `git status`:
```
On branch main
nothing to commit, working tree clean
```

## Alternative for Listing Conflicted Files

```bash
# Also shows conflicted files (along with other status info)
git status

# Output includes:
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#         both modified:   cart.c
#         both modified:   orders.c
#         both modified:   payment.c
```

## Explanation

- **`git diff --name-only --diff-filter=U`**: Lists only the files that are in an "Unmerged" state (conflict markers present). `--diff-filter=U` filters to show only unmerged files, and `--name-only` shows just the file names without diff content.
- **`git merge --abort`**: Cancels the in-progress merge and restores the working directory and index to exactly the state they were in before the merge was initiated. This is safe even if conflict markers are present in files.
- **`git status`**: After the abort, shows a clean working directory with no uncommitted changes, confirming the restore was successful.

## Key Concepts

- **`git merge --abort`**: The safe way to cancel a merge in progress. It is equivalent to undoing the merge and returning to the pre-merge state.
- **Unmerged Files**: Files with conflict markers are in the "Unmerged" state in Git's index
- **`--diff-filter=U`**: Filters the diff output to show only Unmerged files
- **Safety**: `git merge --abort` does not permanently delete anything — it simply reverts the incomplete merge operation
- **When to Use**: Use this when the merge conflicts are too complex, when the feature isn't ready, or when you need more time to coordinate the resolution

## Important Note

`git merge --abort` works correctly when:
- You have NOT yet run `git add` on any conflicted files
- The merge is still in progress (Git is in a merge state)

If you have partially staged resolved files, `git merge --abort` still works, but make sure no unrelated changes were staged before the merge.
