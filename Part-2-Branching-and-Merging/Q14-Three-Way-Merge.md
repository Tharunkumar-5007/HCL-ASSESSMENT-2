# Question 14 – Merging Parallel Work with a Merge Commit

**Level**: Medium

## Problem Statement

Two developers worked in parallel. Vikram added new commits directly to `main`, while Lakshmi built a reports module in `feature/reports`. They edited different files, so no conflict is expected. The team wants the merge to be visible in the history as a separate merge commit.

## Repository State

**Commit history**

| Branch | Commits after the common ancestor C2 |
|--------|--------------------------------------|
| main | C3 (Vikram: fix tax calculation) |
| feature/reports | C4, C5 (Lakshmi: reports module) |

## Task

Write the Git commands to:
1. Switch to `main`.
2. Merge `feature/reports` and always create a merge commit with the message `Merge feature/reports into main`.
3. Display the graph to confirm the merge commit.

## Solution

### Commands

```bash
# Switch to the main branch
git checkout main

# Merge feature/reports with an explicit merge commit and custom message
git merge --no-ff feature/reports -m "Merge feature/reports into main"

# Display the commit graph
git log --oneline --graph
```

## Expected Output

After merging:
```
Merge made by the 'ort' strategy.
 reports.py    | 85 ++++++++++++++++++++++++++++++++++++++++++++++++++++
 report_ui.html| 42 ++++++++++++++++++++++++++
 2 files changed, 127 insertions(+)
 create mode 100644 reports.py
 create mode 100644 report_ui.html
```

After `git log --oneline --graph`:
```
*   f1g2h3i (HEAD -> main) Merge feature/reports into main
|\
| * e4f5g6h (feature/reports) Add report export functionality
| * d3e4f5g Add reports summary view
* | c2d3e4f Fix tax calculation
|/
* b1c2d3e Common ancestor C2
* a0b1c2d C1 Initial commit
```

## Explanation

- **`git checkout main`**: Switches to the `main` branch where the merge will be performed.
- **`git merge --no-ff feature/reports -m "Merge feature/reports into main"`**: The `--no-ff` flag (no fast-forward) forces Git to create a merge commit even if a fast-forward would be possible. The `-m` flag provides a custom message for the merge commit.
- **`git log --oneline --graph`**: Displays history with an ASCII graph showing branches diverging and merging. The merge commit shows two parents (the branch point), confirming the three-way merge.

## Key Concepts

- **Three-Way Merge**: When both branches have diverged, Git finds the common ancestor and merges both sets of changes. It creates a new merge commit with two parents.
- **`--no-ff` (No Fast-Forward)**: Forces Git to always create a merge commit, preserving the fact that a feature branch existed. This is preferred when you want the branch history to be clearly visible.
- **Merge Commit**: Has two parent commits — one from each branch being merged. It records when and how two lines of development were combined.
- **Fast-Forward vs No-FF**:
  - `--ff`: Linear history, no record of branch existence
  - `--no-ff`: Merge commit created, branch history preserved

## Diagram

**Before merge:**
```
     C3  ← (main, HEAD)
    /
C1 ← C2
    \
     C4 ← C5  ← (feature/reports)
```

**After `--no-ff` merge:**
```
     C3 ←── M (main, HEAD)
    /       /
C1 ← C2 ←─/
    \     /
     C4 ← C5  ← (feature/reports)
```

Where `M` is the new merge commit with two parents: C3 and C5.

## When to Use `--no-ff`

The `--no-ff` approach is preferred when:
- You want the history to show that a feature branch existed
- Code reviews and audit trails are important
- The team policy requires merge commits for feature integration
