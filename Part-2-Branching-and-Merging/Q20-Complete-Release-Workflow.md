# Question 20 – Release Week: Feature Branch to Production

**Level**: Hard

## Problem Statement

A team of three is preparing a release of their invoicing system. You must build the invoice feature on its own branch and deliver it to `main` properly. While you are working, a teammate pushes a change to `main` that edits the same lines of `invoice.c` you changed, so you will meet a conflict. The team wants the feature merged with a visible merge commit, and the finished branch removed afterwards.

## Repository State

**Starting point**

| Item | State |
|------|-------|
| Local main | Up to date with origin/main |
| Your task | Create invoice feature |
| Teammate | Will push a conflicting change to invoice.c |
| Remote | origin |

## Task

Write the Git commands, in order, to:
1. Create and switch to `feature/invoice`, then commit your changes to `invoice.c` with the message `Add invoice generation`.
2. Fetch the latest changes and merge `origin/main` into `feature/invoice`.
3. Resolve the conflict in `invoice.c` (keep both changes), stage the file, and complete the merge.
4. Push `feature/invoice` to `origin`.
5. Switch to `main`, merge `feature/invoice` with a merge commit, and push `main`.
6. Delete `feature/invoice` locally and on `origin`.

## Solution

### Step 1 – Create Feature Branch and Commit

```bash
# Create and switch to feature/invoice
git checkout -b feature/invoice

# (Make your changes to invoice.c)
# After editing invoice.c:

# Stage the changes
git add invoice.c

# Commit with the specified message
git commit -m "Add invoice generation"
```

Expected output:
```
Switched to a new branch 'feature/invoice'
[feature/invoice a1b2c3d] Add invoice generation
 1 file changed, 48 insertions(+)
```

---

### Step 2 – Fetch Latest Changes and Merge origin/main

```bash
# Fetch the latest changes from origin
git fetch origin

# Merge origin/main into feature/invoice
git merge origin/main
```

Expected output (conflict detected):
```
Auto-merging invoice.c
CONFLICT (content): Merge conflict in invoice.c
Automatic merge failed; fix conflicts and then commit the result.
```

---

### Step 3 – Resolve the Conflict, Stage and Complete the Merge

```bash
# (Open invoice.c in an editor and resolve the conflict)
# Keep BOTH changes — combine your code and your teammate's code

# Example of resolved invoice.c (conflict markers removed, both changes kept):
# Your change:    + Teammate's change, integrated together

# Stage the resolved file
git add invoice.c

# Complete the merge commit
git commit -m "Merge origin/main into feature/invoice: resolve invoice.c conflict"
```

**How to resolve — keep both changes:**

Before resolution:
```c
<<<<<<< HEAD
// Your invoice generation function
int generate_invoice(Order *order) {
    invoice.total = order->amount;
    invoice.tax = calculate_tax(order->amount);
    return invoice;
}
=======
// Teammate's change: add invoice numbering
void set_invoice_number(Invoice *inv, int seq) {
    inv->number = seq;
}
>>>>>>> origin/main
```

After resolution (keeping both):
```c
// Your invoice generation function
int generate_invoice(Order *order) {
    invoice.total = order->amount;
    invoice.tax = calculate_tax(order->amount);
    return invoice;
}

// Teammate's change: add invoice numbering
void set_invoice_number(Invoice *inv, int seq) {
    inv->number = seq;
}
```

---

### Step 4 – Push feature/invoice to origin

```bash
git push -u origin feature/invoice
```

Expected output:
```
Enumerating objects: 8, done.
Writing objects: 100% (5/5), 1.72 KiB | 1.72 MiB/s, done.
To https://github.com/team/invoicing.git
 * [new branch]      feature/invoice -> feature/invoice
```

---

### Step 5 – Switch to main, Merge with Merge Commit, Push

```bash
# Switch to main
git checkout main

# Pull the latest main to make sure it's up to date
git pull origin main

# Merge feature/invoice with a visible merge commit
git merge --no-ff feature/invoice -m "Merge feature/invoice into main"

# Push main to origin
git push origin main
```

Expected merge output:
```
Merge made by the 'ort' strategy.
 invoice.c | 85 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 85 insertions(+)
```

Expected push output:
```
To https://github.com/team/invoicing.git
   b1c2d3e..f4g5h6i  main -> main
```

---

### Step 6 – Delete feature/invoice Locally and on origin

```bash
# Delete the local branch
git branch -d feature/invoice

# Delete the remote branch
git push origin --delete feature/invoice
```

Expected output:
```
Deleted branch feature/invoice (was d3e4f5g).
To https://github.com/team/invoicing.git
 - [deleted]         feature/invoice
```

## Complete Command Sequence (All Steps)

```bash
# 1. Create feature branch and commit
git checkout -b feature/invoice
git add invoice.c
git commit -m "Add invoice generation"

# 2. Fetch and merge origin/main
git fetch origin
git merge origin/main

# 3. Resolve conflict, stage, complete merge
# (Edit invoice.c to keep both changes)
git add invoice.c
git commit -m "Merge origin/main into feature/invoice: resolve invoice.c conflict"

# 4. Push feature branch
git push -u origin feature/invoice

# 5. Merge into main with visible merge commit
git checkout main
git pull origin main
git merge --no-ff feature/invoice -m "Merge feature/invoice into main"
git push origin main

# 6. Delete the branch
git branch -d feature/invoice
git push origin --delete feature/invoice
```

## Final Verification

```bash
# Verify the commit graph
git log --oneline --graph -10

# Verify the branch is gone
git branch
git branch -r
```

Expected graph:
```
*   f4g5h6i (HEAD -> main, origin/main) Merge feature/invoice into main
|\
| * d3e4f5g Merge origin/main into feature/invoice: resolve invoice.c conflict
| |\
| | * c2d3e4f (Teammate's commit on main) Add invoice numbering function
| |/
| * a1b2c3d Add invoice generation
|/
* 9f8e7d6 Previous main commit
```

## Key Concepts

- **End-to-End Workflow**: This question combines all previous concepts into a realistic release workflow
- **Conflict While Merging origin/main**: Keeping both changes from two developers requires careful manual conflict resolution
- **`--no-ff` for Release Commits**: Visible merge commits on main act as audit checkpoints
- **Branch Cleanup**: Deleting merged branches keeps the repository organized and prevents confusion about active work
- **Team Coordination**: Fetching before merging ensures you work with the latest remote state
