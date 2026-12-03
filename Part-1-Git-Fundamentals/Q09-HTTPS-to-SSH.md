# Question 9 – Moving from HTTPS to SSH

**Level**: Hard

## Problem Statement

Rahul keeps being asked for credentials every time he pushes to GitHub over HTTPS, and GitHub no longer accepts his account password for Git operations. His team lead asks him to set up SSH authentication. His payroll repository currently uses an HTTPS remote.

## Repository State

**Current remote configuration**

| Remote | URL |
|--------|-----|
| origin | https://github.com/rahul/payroll.git |

## Task

Write the commands to:
1. Generate an ed25519 SSH key pair with the comment `rahul@example.com`.
2. Start the SSH agent and add the new private key to it.
3. Display the public key so it can be copied into the GitHub account settings.
4. Test the SSH connection to GitHub.
5. Change the URL of origin to `git@github.com:rahul/payroll.git` and verify the change.

## Solution

### Step 1 – Generate an ed25519 SSH Key Pair

```bash
# Generate a new ed25519 SSH key pair
# -t ed25519 : key type (modern and secure)
# -C "rahul@example.com" : comment to identify the key
ssh-keygen -t ed25519 -C "rahul@example.com"
```

When prompted:
```
Enter file in which to save the key (/home/rahul/.ssh/id_ed25519): [Press Enter for default]
Enter passphrase (empty for no passphrase): [Enter a secure passphrase or press Enter]
Enter same passphrase again: [Repeat passphrase]
```

Output:
```
Your identification has been saved in /home/rahul/.ssh/id_ed25519
Your public key has been saved in /home/rahul/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX rahul@example.com
The key's randomart image is:
+--[ED25519 256]--+
|      .o+.       |
...
+----[SHA256]-----+
```

---

### Step 2 – Start the SSH Agent and Add the Private Key

```bash
# Start the SSH agent in the current shell
eval "$(ssh-agent -s)"

# Add the private key to the SSH agent
ssh-add ~/.ssh/id_ed25519
```

Expected output:
```
Agent pid 12345
Identity added: /home/rahul/.ssh/id_ed25519 (rahul@example.com)
```

---

### Step 3 – Display the Public Key

```bash
# Display the public key content to be copied to GitHub
cat ~/.ssh/id_ed25519.pub
```

Expected output:
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... rahul@example.com
```

> **Action Required**: Copy the entire output line. Then go to GitHub → Settings → SSH and GPG keys → New SSH key → Paste the key and save.

---

### Step 4 – Test the SSH Connection to GitHub

```bash
# Test the SSH connection to GitHub
ssh -T git@github.com
```

Expected output (on success):
```
Hi rahul! You've successfully authenticated, but GitHub does not provide shell access.
```

> If you see this message, authentication is working correctly.

---

### Step 5 – Change the Remote URL and Verify

```bash
# Change the origin URL from HTTPS to SSH
git remote set-url origin git@github.com:rahul/payroll.git

# Verify the new remote URL
git remote -v
```

Expected output:
```
origin  git@github.com:rahul/payroll.git (fetch)
origin  git@github.com:rahul/payroll.git (push)
```

## Key Concepts

- **ed25519**: A modern elliptic-curve algorithm. Preferred over RSA for new SSH keys due to its shorter key length and stronger security.
- **SSH Key Pair**: Consists of a private key (`id_ed25519`) kept secret on your machine, and a public key (`id_ed25519.pub`) added to GitHub.
- **SSH Agent**: A program that holds private keys in memory so you don't have to re-enter the passphrase for every Git operation.
- **`eval "$(ssh-agent -s)"`**: Starts the SSH agent and sets the environment variables in the current shell.
- **`ssh-add`**: Loads a private key into the running SSH agent.
- **`git remote set-url`**: Changes the URL of an existing remote without removing and re-adding it.
- **`ssh -T git@github.com`**: Tests connectivity to GitHub without opening a shell session.

## Security Notes

- Never share or expose your private key (`id_ed25519`)
- Use a strong passphrase when generating the key
- The public key (`id_ed25519.pub`) is safe to share
