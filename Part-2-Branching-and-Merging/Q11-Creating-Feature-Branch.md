# Question 11 – Building a Feature Without Touching main

**Level**: Easy

## Problem Statement

Anitha's team keeps `main` stable at all times. She has been asked to build a search feature for the team's shopping app. She needs a separate line of work where she can commit freely without affecting `main`.

## Repository State

**Branches**

| Branch | Purpose |
|--------|---------|
| main (current) | Stable production code |

## Task

Write the Git commands to:
1. Create a new branch named `feature/search` and switch to it in a single command.
2. Confirm the current branch.
3. List all local branches.

## Solution

### Commands

```bash
# Create and switch to the new branch in one command
git checkout -b feature/search

# Confirm the current branch
git branch --show-current

# List all local branches
git branch
```

### Alternative (using `git switch` - Git 2.23+)

```bash
# Create and switch to the new branch
git switch -c feature/search

# Confirm the current branch
git branch --show-current

# List all local branches
git branch
```

## Expected Output

After `git checkout -b feature/search`:
```
Switched to a new branch 'feature/search'
```

After `git branch --show-current`:
```
feature/search
```

After `git branch`:
```
* feature/search
  main
```

The asterisk (*) indicates the current branch.

## Explanation

- **`git checkout -b feature/search`**: Creates a new branch named `feature/search` and immediately switches to it. This is a shortcut combining `git branch feature/search` and `git checkout feature/search`.
- **`git branch --show-current`**: Displays only the name of the current branch.
- **`git branch`**: Lists all local branches, with the current branch marked by an asterisk.

## Key Concepts

- **Feature Branch**: An isolated branch where development work happens without affecting the stable `main` branch
- **Branch Creation**: By default, the new branch starts from the current commit (HEAD)
- **`git switch` vs `git checkout`**: `git switch` is the newer, more specialized command for switching branches (Git 2.23+). `git checkout` is the older, multi-purpose command that still works.
- **Branch Naming Convention**: Using prefixes like `feature/`, `bugfix/`, or `hotfix/` helps organize branches by purpose

## Workflow Benefit

Working on a feature branch allows:
- Isolating experimental or incomplete work
- Committing frequently without breaking the stable branch
- Easy code review before merging
- Safe abandonment if the feature is cancelled
