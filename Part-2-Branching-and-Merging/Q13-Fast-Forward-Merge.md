# Question 13 – Merging a Finished Feature in a Straight Line

**Level**: Medium

## Problem Statement

The search feature is finished. Since Anitha created `feature/search` from `main`, nobody has committed anything new to `main`. The team lead wants the history to stay a single straight line with no extra merge commit.

## Repository State

**Commit history**

| Branch | Commits (oldest to newest) |
|--------|---------------------------|
| main | C1, C2 |
| feature/search | C1, C2, C3, C4 |

## Task

Write the Git commands to:
1. Switch to `main`.
2. Merge `feature/search` so that Git refuses to merge if a fast-forward is not possible.
3. Display the history as a one-line graph to verify the result.

## Solution

### Commands

```bash
# Switch to the main branch
git checkout main

# Merge feature/search with fast-forward only (fail if not possible)
git merge --ff-only feature/search

# Display the history as a compact graph
git log --oneline --graph
```

## Expected Output

After switching to main:
```
Switched to branch 'main'
```

After fast-forward merge:
```
Updating a1b2c3d..e4f5g6h
Fast-forward
 search.py    | 45 +++++++++++++++++++++++++++++++++++++++++++++
 search.html  | 23 +++++++++++++++++++++++
 2 files changed, 68 insertions(+)
 create mode 100644 search.py
 create mode 100644 search.html
```

After `git log --oneline --graph`:
```
* e4f5g6h (HEAD -> main, feature/search) Add search UI
* d3e4f5g Add search results pagination
* c2d3e4f Implement search query logic
* b1c2d3e Add search endpoint
* a1b2c3d Initial commit
```

**Notice**: The history is a single straight line with no merge commit.

## Explanation

- **`git checkout main`**: Switches to the `main` branch where the merge will be performed.
- **`git merge --ff-only feature/search`**: Merges `feature/search` into `main` using a fast-forward merge. The `--ff-only` flag ensures Git will refuse to merge if a fast-forward is not possible (i.e., if `main` has diverged). This keeps history linear.
- **`git log --oneline --graph`**: Shows commit history in compact format with a visual graph. Since this is a fast-forward merge, there's no branching or merge commit — just a straight line.

## Key Concepts

- **Fast-Forward Merge**: When the target branch (main) hasn't moved forward since the feature branch was created, Git simply moves the branch pointer forward to the latest commit on the feature branch. No merge commit is created.
- **`--ff-only`**: Forces Git to only merge if fast-forward is possible. If `main` has new commits, the merge will fail with an error instead of creating a merge commit.
- **Linear History**: A straight-line history is easier to read and understand, with no merge commit clutter.
- **Alternative Flags**:
  - `--ff` (default): Fast-forward when possible, otherwise create a merge commit
  - `--no-ff`: Always create a merge commit, even when fast-forward is possible
  - `--ff-only`: Only allow fast-forward, fail otherwise

## What If Fast-Forward Is Not Possible?

If `main` had moved forward (someone committed to it), the merge would fail:

```
fatal: Not possible to fast-forward, aborting.
```

In that case, you would need to either:
1. Rebase `feature/search` onto the latest `main` first (see Question 17)
2. Use a regular merge with `git merge feature/search` (creates a merge commit)

## Diagram

**Before merge:**
```
main:           C1 ← C2
                     ↓
feature/search: C1 ← C2 ← C3 ← C4
```

**After fast-forward merge:**
```
main:           C1 ← C2 ← C3 ← C4
feature/search: C1 ← C2 ← C3 ← C4
```

Both branches point to C4; no merge commit was created.
