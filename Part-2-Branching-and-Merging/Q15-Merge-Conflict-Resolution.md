# Question 15 – Resolving a Merge Conflict in the Website Title

**Level**: Medium

## Problem Statement

Vikram changed the page title in `index.html` directly on `main`. At the same time, Lakshmi changed the same line on her branch `feature/footer`. When Vikram tries to merge her branch, Git reports a conflict. After discussion, the team decided the final title must be `TechSoft Student Portal`.

## Repository State

**`index.html` after the merge attempt**

```html
<<<<<<< HEAD
<title>TechSoft Portal</title>
=======
<title>TechSoft Student Portal</title>
>>>>>>> feature/footer
```

## Task

1. Write the command that starts the merge and the command that lists the files with conflicts.
2. Write the final content of the conflicting lines in `index.html` after resolving the conflict.
3. Write the Git commands to mark the file as resolved and complete the merge.

## Solution

### Part 1 – Start the Merge and List Conflicted Files

```bash
# Start the merge (from main branch)
git merge feature/footer

# List files with conflicts
git diff --name-only --diff-filter=U
```

Alternative to list conflicted files:
```bash
# Also shows conflicts via status
git status
```

Output after merge attempt:
```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

Output of `git diff --name-only --diff-filter=U`:
```
index.html
```

Output of `git status`:
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a" to include in what will be committed)
```

---

### Part 2 – Final Content of the Resolved Conflict

After editing `index.html`, the conflicting section should read:

```html
<title>TechSoft Student Portal</title>
```

The conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) must be completely removed. The agreed title `TechSoft Student Portal` (from `feature/footer`) is kept.

---

### Part 3 – Mark as Resolved and Complete the Merge

```bash
# Stage the resolved file to mark it as resolved
git add index.html

# Complete the merge with a commit
git commit -m "Merge feature/footer into main"
```

After commit:
```
[main a1b2c3d] Merge feature/footer into main
```

## Full Conflict Resolution Workflow

```bash
# 1. Start the merge
git merge feature/footer

# 2. Check which files have conflicts
git status

# 3. Open the conflicted file and edit it
# (Remove conflict markers, keep the agreed content)
# nano index.html   OR   code index.html

# 4. Stage the resolved file
git add index.html

# 5. Complete the merge
git commit -m "Merge feature/footer into main"
```

## Understanding Conflict Markers

```
<<<<<<< HEAD
<title>TechSoft Portal</title>
=======
<title>TechSoft Student Portal</title>
>>>>>>> feature/footer
```

| Marker | Meaning |
|--------|---------|
| `<<<<<<< HEAD` | Start of the current branch's version |
| `=======` | Separator between the two versions |
| `>>>>>>> feature/footer` | End of the incoming branch's version |

## Key Concepts

- **Merge Conflict**: Occurs when two branches modify the same part of the same file and Git cannot automatically determine which change to keep
- **Manual Resolution**: The developer must edit the file, remove all conflict markers, and choose the final content
- **`git add` after editing**: Tells Git the conflict in that file is resolved
- **`git commit` to complete**: Finalizes the merge after all conflicts are resolved
- **Team Agreement**: The correct resolution should always be agreed upon by the involved developers, not decided unilaterally
