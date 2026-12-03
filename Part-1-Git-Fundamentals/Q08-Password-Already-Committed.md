# Question 8 – A Password Was Already Committed

**Level**: Medium

## Problem Statement

Rahul committed and pushed `config.env`, which contains a database password. After noticing, he added `config.env` to `.gitignore`, but `git status` still reports changes to the file every time he edits it. He must stop Git from tracking the file, yet keep the file on his computer because the app needs it.

## Repository State

**Current situation**

| Item | State |
|------|-------|
| config.env | Tracked and already pushed to origin |
| .gitignore | Contains the line `config.env` |
| Local copy of config.env | Must stay on disk |

## Task

1. Write the Git commands to remove `config.env` from tracking without deleting the local file, commit the change with the message `Stop tracking config.env`, and push it.
2. In one or two sentences, explain why adding the file to `.gitignore` alone did not stop Git from tracking it.
3. In one sentence, state what else Rahul should do about the password that was pushed.

## Solution

### Part 1 – Commands

```bash
# Remove config.env from Git's index (tracking) but keep the file on disk
git rm --cached config.env

# Stage the .gitignore update (it already contains config.env)
git add .gitignore

# Commit the removal
git commit -m "Stop tracking config.env"

# Push to origin
git push origin main
```

## Expected Output

After `git rm --cached`:
```
rm 'config.env'
```

After commit:
```
[main c3d4e5f] Stop tracking config.env
 1 file changed, 0 insertions(+), 0 deletions(-)
 delete mode 100644 config.env
```

After push:
```
To https://github.com/rahul/payroll.git
   b2c3d4e..c3d4e5f  main -> main
```

After push, `config.env` still exists locally, and future `git status` will no longer mention it.

---

### Part 2 – Why .gitignore Alone Did Not Help

`.gitignore` only prevents **untracked** files from being added to Git. Once a file is already being tracked (it has been committed at least once), Git continues to monitor it regardless of `.gitignore`. The `.gitignore` file has no effect on files that are already in Git's index (tracking database).

---

### Part 3 – What Else Rahul Should Do About the Exposed Password

Rahul must **immediately revoke and rotate the exposed database password** (change it in the database server and update the local `config.env` with the new password), because the old password is permanently stored in the repository's Git history and can be retrieved by anyone with access to the repository.

## Key Concepts

- **`git rm --cached <file>`**: Removes the file from Git's index (stops tracking) while leaving the actual file untouched on disk. The `--cached` flag is what prevents the local file from being deleted.
- **Git History is Permanent**: Even after removing a file from tracking, previous commits still contain the file. The password remains in history unless a full history rewrite is performed (using tools like `git filter-repo`).
- **Secret Rotation**: The safest response to a leaked credential is always to rotate it immediately, since removing it from future commits does not erase it from past ones.

## Additional Note on Full Cleanup (Advanced)

To fully remove the password from history (not required for this question but good practice):

```bash
# Using git filter-repo (must be installed separately)
git filter-repo --path config.env --invert-paths

# After history rewrite, force push all branches
# (WARNING: coordinate with all team members first)
git push origin --force --all
```

This rewrites commit history, which is a destructive operation requiring team coordination.
