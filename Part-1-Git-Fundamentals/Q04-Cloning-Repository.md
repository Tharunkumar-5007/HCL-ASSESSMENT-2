# Question 4 – Joining a Team by Cloning the Repository

**Level**: Easy

## Problem Statement

Priya has joined the TechSoft team. The company stores its inventory project on GitHub at `https://github.com/techsoft/inventory-system.git`. She wants a local copy on her laptop, in a folder named `inventory` instead of the default folder name.

## Task

Write the Git commands to:
1. Clone the repository into a local folder named `inventory`.
2. Move into that folder.
3. Show the commit history with one line per commit.

## Solution

### Commands

```bash
# Clone the repository into a folder named 'inventory'
git clone https://github.com/techsoft/inventory-system.git inventory

# Move into the cloned folder
cd inventory

# Show compact commit history (one line per commit)
git log --oneline
```

## Expected Output

Cloning:
```
Cloning into 'inventory'...
remote: Enumerating objects: 42, done.
remote: Counting objects: 100% (42/42), done.
remote: Compressing objects: 100% (28/28), done.
Receiving objects: 100% (42/42), 15.32 KiB | 2.19 MiB/s, done.
```

History display:
```
9f3a2b1 (HEAD -> main, origin/main) Add inventory reporting module
4d5e6f7 Fix stock calculation bug
1a2b3c4 Add product categories
8e9f0a1 Initial commit
```

## Explanation

- **`git clone <url> inventory`**: Clones the remote repository to a local directory named `inventory`. Providing a directory name as the second argument overrides the default (which would be `inventory-system` based on the URL).
- **`cd inventory`**: Changes the current directory into the newly cloned folder.
- **`git log --oneline`**: Displays the commit history in a compact format, showing one commit per line with the short hash and message.

## Key Concepts

- **Cloning**: Creates a complete local copy of a remote repository including all commits, branches, and history
- **Custom Folder Name**: The second argument to `git clone` specifies the local directory name
- **Origin Remote**: After cloning, Git automatically configures `origin` as the remote alias pointing to the source URL
- **`git log --oneline`**: A convenient way to review commit history compactly; each line shows the abbreviated commit hash and message
