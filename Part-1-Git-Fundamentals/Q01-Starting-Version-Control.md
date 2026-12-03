# Question 1 – Starting Version Control for a Billing Project

**Level**: Easy

## Problem Statement

Meera is a first-year student building a billing program in C. Her project folder `billing-app` contains three files, but the folder is not yet under version control. She wants Git to start tracking the project.

## Repository State

**Current folder contents**

| File | Git Status |
|------|------------|
| billing.c | Not tracked (no repository yet) |
| utils.c | Not tracked (no repository yet) |
| README.md | Not tracked (no repository yet) |

## Task

Write the Git commands to:
1. Initialise a new Git repository inside the billing-app folder, with main as the first branch.
2. Display the repository status so that the three files are listed as untracked.

## Solution

### Commands

```bash
# Initialize a new Git repository with main as the default branch
git init -b main

# Display the repository status
git status
```

### Alternative (for Git versions before 2.28)

```bash
# Initialize repository
git init

# Rename the default branch to main
git branch -M main

# Display the repository status
git status
```

## Expected Output

```
Initialized empty Git repository in /path/to/billing-app/.git/
```

```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        billing.c
        utils.c

nothing added to commit but untracked files present (use "git add" to track)
```

## Explanation

- **`git init -b main`**: Creates a new Git repository in the current directory and sets `main` as the initial branch name. The `-b` flag specifies the branch name.
- **`git status`**: Shows the working tree status, displaying which files are untracked, modified, or staged. Here it lists all three files as untracked since no commits have been made yet.

## Key Concepts

- **Repository Initialization**: The first step in version control is creating a Git repository using `git init`
- **Untracked Files**: Files that exist in the working directory but are not yet tracked by Git
- **Default Branch**: Git 2.28+ allows specifying the initial branch name during initialization
