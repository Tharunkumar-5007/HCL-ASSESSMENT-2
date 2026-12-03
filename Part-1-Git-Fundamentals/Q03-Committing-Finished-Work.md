# Question 3 – Committing Only the Finished Work

**Level**: Easy

## Problem Statement

Divya is working on an attendance tool. She has finished the attendance report, but her personal file `notes.txt` contains rough ideas that she does not want in the project history yet.

## Repository State

**Working directory**

| File | Status |
|------|--------|
| attendance.py | Modified |
| report.py | New (untracked) |
| notes.txt | Modified |

## Task

Write the Git commands to:
1. Stage only `attendance.py` and `report.py`.
2. Commit them with the message `Add attendance report`.
3. Check the status to confirm that `notes.txt` is still modified but not committed.

## Solution

### Commands

```bash
# Stage only the two finished files (not notes.txt)
git add attendance.py report.py

# Commit only the staged files
git commit -m "Add attendance report"

# Verify notes.txt is still unstaged
git status
```

## Expected Output

After commit:
```
[main b2c3d4e] Add attendance report
 2 files changed, 85 insertions(+)
 create mode 100644 report.py
```

After `git status`:
```
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   notes.txt

no changes added to commit (use "git add" and/or "git commit -a" to include in what will be committed)
```

## Explanation

- **`git add attendance.py report.py`**: Stages only the specified files. By naming them explicitly, `notes.txt` is intentionally excluded from the staging area.
- **`git commit -m "Add attendance report"`**: Commits only the staged files. Git does not automatically commit unstaged changes.
- **`git status`**: After the commit, `notes.txt` still appears as modified but unstaged, confirming it was left out.

## Key Concepts

- **Selective Staging**: Git lets you choose exactly which files to include in a commit, enabling clean, focused commits
- **Staging Area (Index)**: The intermediate area where changes are prepared before committing
- **Unstaged Changes**: Modified files that have not been added to the staging area remain visible in `git status` as "Changes not staged for commit"
- **Atomic Commits**: Best practice is to commit only related, logically grouped changes together
