# Git & SSH Setup Guide (Windows + Linux + Multiple Accounts)

## Overview

This guide explains how to:

- Install Git
- Generate SSH keys
- Add SSH keys to GitHub
- Configure multiple Git accounts
- Verify secure connection

---

## 1️⃣ Install Git

### Linux (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install git -y
```

### Linux (Fedora)

```bash
sudo dnf install git -y
```

### Windows

Download and install Git from: https://git-scm.com/download/win

After installation, open:

- **Git Bash** (recommended)
- Or **PowerShell**

### Verify Installation

```bash
git --version
```

---

## 2️⃣ Configure Git Global Identity

> Use company email for company repositories.

```bash
git config --global user.name "Your Name"
git config --global user.email "tech@steerio.com"
```

**Verify:**

```bash
git config --global --list
```

---

## 3️⃣ Generate SSH Key (Recommended: ED25519)

### Linux / Git Bash (Windows)

#### Create Company SSH Key

```bash
ssh-keygen -t ed25519 -C "tech@steerio.com"
```

When prompted:

- **Enter file in which to save the key:** Use `~/.ssh/id_ed25519_steerio`
- Set a **strong passphrase**.

---

## 4️⃣ Start SSH Agent

### Linux

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_steerio
```

### Windows (Git Bash)

```bash
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519_steerio
```

---

## 5️⃣ Add SSH Key to GitHub

**Copy public key:**

```bash
cat ~/.ssh/id_ed25519_steerio.pub
```

Copy the output, then:

1. Go to **GitHub → Settings → SSH and GPG Keys → New SSH Key**
2. **Title:** `Steerio Work Machine`
3. Paste the public key
4. Save

---

## 6️⃣ Configure Multiple Git Accounts (Personal + Company)

This is required if you use both a personal GitHub and the Steerio GitHub organization.

### Step 1 — Generate Second Key

Example for personal:

```bash
ssh-keygen -t ed25519 -C "personal@email.com"
```

Save as `~/.ssh/id_ed25519_personal`, then add it:

```bash
ssh-add ~/.ssh/id_ed25519_personal
```

### Step 2 — Configure SSH Config File

Edit the config file:

```bash
nano ~/.ssh/config
```

On Windows, the file is located at: `C:\Users\YourName\.ssh\config`

Add the following:

```
# Steerio Account
Host github-steerio
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_steerio
    IdentitiesOnly yes

# Personal Account
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes
```

Save the file.

---

## 7️⃣ Clone Repositories Using Correct Host

### For Steerio

```bash
git clone git@github-steerio:steerio/steerio-platform.git
```

### For Personal

```bash
git clone git@github-personal:yourusername/project.git
```

> **Important:** You **MUST** use the custom Host alias (`github-steerio` or `github-personal`).

---

## 8️⃣ Local Repository-Level Identity (Optional Best Practice)

Inside a company repo, run:

```bash
git config user.name "Your Name"
git config user.email "tech@steerio.com"
```

This overrides global settings for that specific repository.

---

## 9️⃣ Verify SSH Connection

```bash
ssh -T git@github-steerio
```

You should see:

```
Hi username! You've successfully authenticated.
```

---

## 🔐 Security Best Practices

- Always use **ED25519** (not RSA unless required)
- Use a **passphrase**
- **Never share** private keys
- Set correct permissions:

**Linux:**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_*
chmod 600 ~/.ssh/config
```

---

## 🛠 Troubleshooting

### Permission Denied (publickey)

Check loaded keys:

```bash
ssh-add -l
```

If no keys are listed:

```bash
ssh-add ~/.ssh/id_ed25519_steerio
```

### Wrong Account Used

Run:

```bash
ssh -T git@github-steerio
```

If the wrong username appears, check:

- SSH config file
- Correct `IdentityFile` path
- Correct clone URL

---

## 🧠 Recommended Structure for Steerio Team

Every developer should:

- Create a company SSH key
- Use company email in company repos
- Never push company code with a personal account
- Use organization-based access control

---

## ✅ Final Checklist

- [ ] Git installed
- [ ] SSH key generated
- [ ] SSH agent running
- [ ] Key added to GitHub
- [ ] SSH config configured
- [ ] Repo cloned with correct alias
- [ ] Verified authentication
