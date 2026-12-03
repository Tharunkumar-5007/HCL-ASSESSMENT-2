# Question 7 – Keeping Passwords and Build Files Out of Git

**Level**: Medium

## Problem Statement

A team is building a C application. The project folder contains source files, a configuration file with the database password, a build folder created by the compiler, and log files. Only the source files should be shared. One log file, `audit.log`, must still be tracked because the auditors need it.

## Repository State

**Project folder**

| Path | Should Git track it? |
|------|---------------------|
| main.c | Yes |
| utils.c | Yes |
| config.env (contains DB password) | No |
| build/ (compiler output folder) | No |
| debug.log, error.log | No |
| audit.log | Yes (exception) |

## Task

Write the content of the `.gitignore` file, and then the Git commands to:
1. Check the status to confirm that only `main.c`, `utils.c`, `audit.log` and `.gitignore` are shown as untracked.
2. Stage and commit these files with the message `Add source files and gitignore`.

## Solution

### .gitignore File Content

```
# Ignore environment/config file containing credentials
config.env

# Ignore all compiler build output
build/

# Ignore all log files
*.log

# But track the audit log as an exception
!audit.log
```

### Git Commands

```bash
# Check the status to confirm only desired files appear
git status

# Stage the files that should be committed
git add main.c utils.c audit.log .gitignore

# Commit them with the specified message
git commit -m "Add source files and gitignore"
```

## Expected Output

After `git status`:
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        audit.log
        main.c
        utils.c

nothing added to commit but untracked files present (use "git add" to track)
```

Note: `config.env`, `build/`, `debug.log`, and `error.log` do NOT appear because they are covered by `.gitignore`.

After commit:
```
[main (root-commit) a1b2c3d] Add source files and gitignore
 4 files changed, 128 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 audit.log
 create mode 100644 main.c
 create mode 100644 utils.c
```

## .gitignore Pattern Explanation

| Pattern | Meaning |
|---------|---------|
| `config.env` | Ignores the exact file `config.env` |
| `build/` | Ignores the entire `build` directory |
| `*.log` | Ignores all files ending in `.log` in any directory |
| `!audit.log` | Exception: un-ignores `audit.log` even though `*.log` would match it |

## Key Concepts

- **`.gitignore`**: A file that tells Git which files and directories to ignore
- **Glob Patterns**: Wildcards like `*` match multiple files (e.g., `*.log` matches all log files)
- **Negation Pattern (`!`)**: Adding `!` before a pattern creates an exception, re-including previously excluded files
- **Directory Trailing Slash**: `build/` specifically matches a directory, not a file named `build`
- **Security Best Practice**: Always add sensitive files (credentials, API keys) to `.gitignore` before the first commit
