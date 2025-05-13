# GitHub SSH Keys Cheat Sheet
> Everything you need to know—fast—about personal SSH keys, deploy keys, and multi-key setups on GitHub.


## 1. Quick Reference (TL;DR)

| Goal | Single-line Command / Location |
|------|-------------------------------|
| **Generate personal key** | `ssh-keygen -t ed25519 -C "you@example.com"` |
| **List loaded keys** | `ssh-add -l` |
| **Add key to agent** | `ssh-add ~/.ssh/id_ed25519` |
| **Copy pubkey to clipboard** | `pbcopy < ~/.ssh/id_ed25519.pub` (mac) / `clip < ~/.ssh/id_ed25519.pub` (Win) |
| **Add pubkey to account** | _GitHub ➜ Settings ➜ SSH and GPG keys ➜ **New SSH key**_ |
| **Create repo deploy key** | _Repo ➜ Settings ➜ Deploy keys ➜ **Add deploy key**_ |


## 2. Personal SSH Keys

### 2.1 Generate a Key

```bash
ssh-keygen -t ed25519 -a 100 -C "you@example.com" -f ~/.ssh/id_ed25519
```

* `-t ed25519` modern, smaller, faster  
* `-a 100` key-stretching rounds  
* `-C` comment (email)  
* `-f` output file  

### 2.2 Add Key to the Agent

```bash
eval "$(ssh-agent -s)"         # start agent
ssh-add --apple-use-keychain ~/.ssh/id_ed25519   # macOS (stores passphrase)
# or
ssh-add ~/.ssh/id_ed25519      # Linux / WSL / Git Bash
```

> **Windows**: use Git for Windows Bash **or** `Start-SSHAgent` in PowerShell.

### 2.3 Upload Key to GitHub

1. Copy `~/.ssh/id_ed25519.pub` to clipboard.  
2. GitHub → **Settings → SSH and GPG keys → New SSH key**.  
3. Paste, name it, Save.


## 3. Deploy Keys

| Property | Personal Key | Deploy Key |
|----------|--------------|------------|
| Scope | Entire user/org | **Single repository** |
| Auth type | User identity | Machine / CI / server |
| Permissions | Any repo the user can access | Read-only (default) or read-write |
| Recommended for | Local dev laptops | CI runners, production servers |

### 3.1 Create & Add a Deploy Key

```bash
ssh-keygen -t ed25519 -C "deploy@my-app" -f ~/.ssh/myapp_deploy_ed25519
```

1. Repo → **Settings → Deploy keys → Add deploy key**.  
2. Choose **Allow write access** only if your automation must push.  
3. Save. GitHub fingerprints the key and displays it under the repo.

### 3.2 Rotate Deploy Keys

* Generate a new key.  
* Add it first → verify CI works → remove the old key.  
* Document expiry with a calendar reminder.

## 4. Working with Multiple Keys

`~/.ssh/config`

```sshconfig
# Default GitHub (personal)
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

# Deploy key for my-app repo
Host github-myapp
  HostName github.com
  User git
  IdentityFile ~/.ssh/myapp_deploy_ed25519
  IdentitiesOnly yes
```

Clone with the custom host alias:

```bash
git clone git@github-myapp:your-org/my-app.git
```

## 5. Best Practices

* **Use `ed25519`** over RSA (unless older systems require RSA ≥ 4096 bits).  
* **Always set a passphrase** for personal keys. Use macOS Keychain / ssh-agent.  
* **Separate keys** per environment (dev, staging, prod).  
* **Least privilege**: deploy keys are read-only unless writes are essential.  
* **Key rotation** every 6–12 months (automate reminders).  
* **Restrict CI keys** with GitHub Apps or fine-grained PATs if you need broader repo access.


## 6. Troubleshooting

| Message | Fix |
|---------|-----|
| `Permission denied (publickey)` | Key not added to agent **or** wrong host alias/`IdentityFile`. |
| `Host key verification failed` | `ssh-keygen -R github.com && ssh -T git@github.com` to refresh known_hosts. |
| Git asks for password | Remote URL is HTTPS; switch to SSH: `git remote set-url origin git@github.com:owner/repo.git` |
| CI fails after key rotate | Check `ssh -v -T` in job logs; update `SSH_KNOWN_HOSTS` or wrong file perms (`chmod 600`). |


## 7. Command Snack Pack

```bash
# Test auth
ssh -T git@github.com

# View key fingerprint
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# Remove old host entry
ssh-keygen -R github.com

# Show public key (any OS)
cat ~/.ssh/id_ed25519.pub
```

## 8. Further Reading

* GitHub Docs → [Connecting to GitHub with SSH](https://docs.github.com/authentication/connecting-to-github-with-ssh)  
* GitHub Docs → [Managing Deploy Keys](https://docs.github.com/deploy-keys)  
* OpenSSH Manual → [`ssh_config`](https://man.openbsd.org/ssh_config)  


**Happy coding!** Your pull-panda is safe behind those keys. 🐼🔑
