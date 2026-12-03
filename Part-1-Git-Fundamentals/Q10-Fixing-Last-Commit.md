# Question 10 – Fixing the Last Commit Before Pushing

**Level**: Hard

## Problem Statement

Sneha committed her login page with the message `Add loginn page`. She then noticed two mistakes: the message has a spelling error, and she forgot to include `login.css`. The commit is still only on her laptop and has not been pushed.

## Repository State

**Local history (newest first)**

| Commit | Message | Pushed? |
|--------|---------|---------|
| a1b2c3d | Add loginn page | No |
| 9f8e7d6 | Add database connection | Yes |

**Working directory**

| File | Status |
|------|--------|
| login.css | New (untracked) |

## Task

1. Write the Git commands to add `login.css` to the last commit and correct the message to `Add login page`, without creating a new commit. Then show the history to verify.
2. Explain in one or two sentences why this approach should not be used on a commit that has already been pushed to a shared branch.

## Solution

### Part 1 – Commands

```bash
# Stage the forgotten file
git add login.css

# Amend the last commit with the new file and corrected message
git commit --amend -m "Add login page"

# Display the history to verify the change
git log --oneline
```

## Expected Output

After `git commit --amend`:
```
[main b2c3d4e] Add login page
 Date: Thu Dec 3 10:15:23 2026 +0530
 3 files changed, 95 insertions(+)
 create mode 100644 login.html
 create mode 100644 login.js
 create mode 100644 login.css
```

After `git log --oneline`:
```
b2c3d4e (HEAD -> main) Add login page
9f8e7d6 (origin/main) Add database connection
c1a2b3c Initial commit
```

**Notice**: The commit hash changed from `a1b2c3d` to `b2c3d4e` because amending creates a new commit that replaces the old one.

---

### Part 2 – Why Not Use `--amend` on Pushed Commits

Amending a commit changes its hash, effectively creating a new commit that **replaces** the old one. If the original commit has already been pushed and teammates have based their work on it, amending creates divergent history. Teammates will face merge conflicts or rejected pushes because their history no longer matches the remote. The amended commit would require a force push, which can overwrite collaborators' work.

**Alternative Explanation**: Amending rewrites history by changing the commit hash. Once a commit is shared on a remote branch, other developers may have already pulled and built on top of it, so replacing it causes conflicts and breaks their workflow.

## Key Concepts

- **`git commit --amend`**: Replaces the most recent commit with a new commit that includes the currently staged changes and/or a new message
- **Commit Hash Changes**: Amending changes the commit SHA, creating a new commit object in Git's database
- **Local-Only Operation**: Safe to use on commits that exist only on your machine and have not been pushed
- **Force Push Risk**: If you amend a pushed commit, you must `git push --force`, which is dangerous on shared branches
- **Alternative for Shared History**: If the commit is already pushed, make a new commit to add the missing file instead of amending

## Additional Options

### Amend without changing the message:
```bash
git add login.css
git commit --amend --no-edit
```

### Amend with an interactive editor for the message:
```bash
git add login.css
git commit --amend
# (Opens default editor to modify the commit message)
```
