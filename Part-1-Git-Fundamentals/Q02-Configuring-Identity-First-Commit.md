# Question 2 – Configuring Identity and Making the First Commit

**Level**: Easy

## Problem Statement

Arjun has just installed Git on a new laptop and created a repository for his college website. The folder contains `index.html` and `style.css`. Git does not yet know his name and email, so his commits would not carry the correct author details.

## Repository State

**Working directory**

| File | Status |
|------|--------|
| index.html | Untracked |
| style.css | Untracked |

## Task

Write the Git commands to:
1. Set the user name to `Arjun Kumar` and the email to `arjun@example.com` for every repository on this computer.
2. Stage both files.
3. Create the first commit with the message `Add initial landing page`.

## Solution

### Commands

```bash
# Set global user name
git config --global user.name "Arjun Kumar"

# Set global user email
git config --global user.email "arjun@example.com"

# Stage both files
git add index.html style.css

# Create the first commit
git commit -m "Add initial landing page"
```

### Alternative (staging all files at once)

```bash
# Configure identity
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"

# Stage all files
git add .

# Create the first commit
git commit -m "Add initial landing page"
```

## Expected Output

```
[main (root-commit) a1b2c3d] Add initial landing page
 2 files changed, 45 insertions(+)
 create mode 100644 index.html
 create mode 100644 style.css
```

## Verification

```bash
# View commit history with author details
git log --oneline

# Check configured identity
git config --global user.name
git config --global user.email
```

## Explanation

- **`git config --global user.name "Arjun Kumar"`**: Sets the user name globally for all repositories on this machine. The `--global` flag makes this configuration apply system-wide.
- **`git config --global user.email "arjun@example.com"`**: Sets the user email globally. This information appears in every commit.
- **`git add index.html style.css`**: Stages both files, preparing them to be included in the next commit.
- **`git commit -m "Add initial landing page"`**: Creates the first commit with the specified message. The `-m` flag allows writing the commit message inline.

## Key Concepts

- **Global Configuration**: User identity set with `--global` applies to all repositories on the machine
- **Local Configuration**: Use `--local` (default) to set identity for a single repository only
- **Commit Author**: Every commit records who made it using the configured name and email
- **Staging Area**: Files must be staged before they can be committed
- **Root Commit**: The first commit in a repository is called a root commit
