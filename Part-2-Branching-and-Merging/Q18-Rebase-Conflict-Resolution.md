# Question 18 – Conflict in the Middle of a Rebase

**Level**: Hard

## Problem Statement

Ishita is rebasing `feature/discount` onto `main`. Git stops with a conflict in `pricing.c`, because `main` changed the same line to set a discount of 10 and her branch set it to 15. The business team has confirmed that the correct final discount is 15.

## Repository State

**`pricing.c` during the rebase**

```c
<<<<<<< HEAD
#define DISCOUNT_RATE 10
=======
#define DISCOUNT_RATE 15
>>>>>>> a4f21c9 (Increase discount to 15)
```

## Task

1. Write the final content of the conflicting line in `pricing.c`.
2. Write the Git commands to mark the conflict as resolved and continue the rebase.
3. Write the Git command Ishita could use instead if she decided to cancel the whole rebase and return to the state before it started.

## Solution

### Part 1 – Final Content of the Resolved Conflict

After resolving, the conflicting section in `pricing.c` should contain:

```c
#define DISCOUNT_RATE 15
```

Both conflict markers and the `HEAD` version are removed. Only Ishita's value (15) is kept, as confirmed by the business team.

---

### Part 2 – Mark Conflict as Resolved and Continue Rebase

```bash
# Stage the resolved file to mark it as resolved
git add pricing.c

# Continue the rebase to replay the remaining commits
git rebase --continue
```

Expected output (after `git rebase --continue`):
```
[detached HEAD a4f21c9] Increase discount to 15
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/feature/discount.
```

---

### Part 3 – Abort the Rebase (If Needed)

```bash
# Cancel the entire rebase and return to the state before it started
git rebase --abort
```

Expected output:
```
(no output — the branch is restored to its original state)
```

After `git rebase --abort`, `feature/discount` returns to its original position, and the working directory is clean as it was before the rebase began.

## Full Workflow for Resolving a Rebase Conflict

```bash
# Rebase pauses with a conflict
# (Git shows the conflict in pricing.c)

# 1. Open pricing.c in an editor
# 2. Remove conflict markers
# 3. Keep the correct value: #define DISCOUNT_RATE 15

# 4. Stage the resolved file
git add pricing.c

# 5. Continue the rebase
git rebase --continue

# If more conflicts occur in later commits, repeat steps 1–5
# When all commits are replayed, the rebase is complete
```

## Understanding the Conflict Context

```
<<<<<<< HEAD
#define DISCOUNT_RATE 10
=======
#define DISCOUNT_RATE 15
>>>>>>> a4f21c9 (Increase discount to 15)
```

| Part | Meaning |
|------|---------|
| `<<<<<<< HEAD` | The version from main (discount = 10, the base being rebased onto) |
| `=======` | Separator |
| `>>>>>>> a4f21c9` | Ishita's commit being replayed (discount = 15) |

Since the business team confirmed 15 is correct, Ishita's version wins.

## Key Concepts

- **Rebase Pauses on Conflict**: Unlike a merge, rebase replays commits one at a time. It stops at each commit that has a conflict.
- **`git add` before `--continue`**: The resolved file must be staged before the rebase can continue.
- **`git rebase --continue`**: Resumes the rebase, moving on to replay the next commit.
- **`git rebase --abort`**: Cancels the entire rebase and restores the branch to its original state (before `git rebase` was run).
- **`git rebase --skip`**: (Not used here) Skips the current conflicting commit entirely — only use this if the commit's changes have already been applied elsewhere.

## Comparison with Merge Conflict Resolution

| Step | Merge Conflict | Rebase Conflict |
|------|---------------|-----------------|
| Edit file | Same | Same |
| Stage file | `git add <file>` | `git add <file>` |
| Continue | `git commit` | `git rebase --continue` |
| Abort | `git merge --abort` | `git rebase --abort` |
