# ssh

> Secure Shell — connect to remote machines, authenticate with keys, and manage multiple identities cleanly via `~/.ssh/config`.

**Docs:** [openssh.com/manual.html](https://www.openssh.com/manual.html) | **Install:** built-in on most Linux distros (`openssh-client`)

---

## Quick Reference

```bash
# generate a named ed25519 key (one per service)
ssh-keygen -t ed25519 -C "you@example.com" -f ~/.ssh/keyname

# add key to ssh-agent (avoids retyping passphrase)
ssh-add ~/.ssh/keyname

# copy public key to a server
ssh-copy-id -i ~/.ssh/keyname.pub user@host

# connect using config alias
ssh myhost

# test a connection (great for GitHub etc.)
ssh -T git@github.com

# verbose connection (debug)
ssh -vT git@github.com
```

---

## Core Concepts

- **Key pair = public + private.** The public (`.pub`) goes on the server, the private stays on your machine. Never share the private one.
- **One key per service** is a good default — if a key is compromised or rotated, the blast radius is one host.
- **`~/.ssh/config` is the productivity multiplier.** Define aliases, tell SSH which key to use for which host, and stop typing long commands.
- **`ssh-agent` holds decrypted keys in memory** so you don't retype the passphrase every connection.
- **Permissions matter.** SSH refuses to use keys/configs with loose permissions (group/world readable).

---

## Syntax

```
ssh [OPTIONS] [user@]host [command]
```

- No `command` → opens an interactive shell
- With `command` → runs it remotely and exits

---

## Common Flags / Options

```bash
# -i => use specific identity (private key)
ssh -i ~/.ssh/keyname user@host

# -p => use non-default port
ssh -p 2222 user@host

# -T => disable pseudo-terminal allocation (used by GitHub etc.)
ssh -T git@github.com

# -v / -vv / -vvv => verbose, more verbose, debug-level
ssh -v user@host

# -A => forward ssh-agent (use local keys on remote host)
ssh -A user@host

# -L => local port forward (local:host:remote)
ssh -L 8080:localhost:80 user@host

# -R => remote port forward (reverse tunnel)
ssh -R 9000:localhost:3000 user@host

# -N => don't execute remote command (use with port forwarding)
ssh -N -L 8080:localhost:80 user@host

# -f => background after authentication
ssh -fN -L 8080:localhost:80 user@host

# -o => override config option inline
ssh -o IdentitiesOnly=yes -i ~/.ssh/keyname user@host
```

---

## ssh-keygen — generate keys

```bash
# recommended: ed25519 (modern, fast, secure)
ssh-keygen -t ed25519 -C "comment-or-email" -f ~/.ssh/keyname

# RSA fallback (for legacy systems that don't support ed25519)
ssh-keygen -t rsa -b 4096 -C "comment" -f ~/.ssh/keyname

# change a key's passphrase
ssh-keygen -p -f ~/.ssh/keyname

# show key fingerprint
ssh-keygen -lf ~/.ssh/keyname.pub

# extract public key from a private key (if .pub was lost)
ssh-keygen -y -f ~/.ssh/keyname > ~/.ssh/keyname.pub
```

---

## ssh-agent & ssh-add

```bash
# start the agent (if not already running)
eval "$(ssh-agent -s)"

# add a key to the agent
ssh-add ~/.ssh/keyname

# list loaded keys
ssh-add -l

# remove a key from the agent
ssh-add -d ~/.ssh/keyname

# remove all keys
ssh-add -D

# add with custom lifetime (seconds)
ssh-add -t 3600 ~/.ssh/keyname
```

---

## ~/.ssh/config — the workflow

The whole point: stop memorizing IPs, ports, and key paths.

```bash
# location
~/.ssh/config

# example
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_personal
    IdentitiesOnly yes
    AddKeysToAgent yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_work
    IdentitiesOnly yes

Host the-forge
    HostName 123.45.67.89
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle_forge
    IdentitiesOnly yes
    AddKeysToAgent yes

Host *.lan
    User rafael
    IdentityFile ~/.ssh/homelab
    StrictHostKeyChecking no   # only for trusted local networks!

# fallback for everything else
Host *
    AddKeysToAgent yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### Common config keys

| Key | Purpose |
|---|---|
| `Host` | alias to type — `ssh the-forge` |
| `HostName` | actual hostname or IP |
| `User` | remote username |
| `Port` | non-default port |
| `IdentityFile` | path to private key |
| `IdentitiesOnly yes` | use ONLY this key (don't try every key in agent) |
| `AddKeysToAgent yes` | auto-add to ssh-agent on first use |
| `ForwardAgent yes` | enable agent forwarding (`-A` by default) |
| `ServerAliveInterval` | send keepalive every N seconds |
| `ProxyJump` | bounce through another host (`-J`) |
| `LocalForward` | persistent `-L` tunnel |

---

## Real-World Use Cases

### Generate a named key for a new service

```bash
# one key per service — clean separation
ssh-keygen -t ed25519 -C "github-personal" -f ~/.ssh/github_personal
```

### Register the public key on a server

```bash
# copies ~/.ssh/keyname.pub into the server's ~/.ssh/authorized_keys
ssh-copy-id -i ~/.ssh/keyname.pub user@host

# manual alternative if ssh-copy-id isn't available
cat ~/.ssh/keyname.pub | ssh user@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### Register the public key on GitHub/GitLab

```bash
# print the public key, then paste into GitHub → Settings → SSH Keys
cat ~/.ssh/github_personal.pub
```

### Multiple GitHub accounts (personal + work)

```bash
# in ~/.ssh/config — use different Host aliases
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_personal
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_work
    IdentitiesOnly yes

# clone using the alias
git clone git@github-work:company/repo.git
```

### Set up a new homelab/VPS connection from scratch

```bash
# 1. generate a dedicated key
ssh-keygen -t ed25519 -C "the-forge" -f ~/.ssh/oracle_forge

# 2. copy it to the server (first connection still uses password)
ssh-copy-id -i ~/.ssh/oracle_forge.pub ubuntu@123.45.67.89

# 3. add a config entry
cat >> ~/.ssh/config << 'EOF'

Host the-forge
    HostName 123.45.67.89
    User ubuntu
    IdentityFile ~/.ssh/oracle_forge
    IdentitiesOnly yes
    AddKeysToAgent yes
EOF

# 4. connect
ssh the-forge
```

### Run a one-off remote command

```bash
ssh the-forge "docker ps"
ssh the-forge "df -h | grep /dev"
```

### Fix permissions after copying ~/.ssh from another machine

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_* ~/.ssh/*_key      # private keys
chmod 644 ~/.ssh/*.pub                   # public keys
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/known_hosts
```

### Tunnel a remote service to your laptop

```bash
# access remote port 5432 (postgres) as if it's local
ssh -L 5432:localhost:5432 the-forge

# background, no shell
ssh -fN -L 5432:localhost:5432 the-forge
```

### Use a jump host to reach an internal machine

```bash
# one-shot
ssh -J jumpuser@bastion.example.com user@internal.host

# in ~/.ssh/config
Host internal
    HostName 10.0.0.42
    User admin
    ProxyJump bastion.example.com
```

---

## Combining with Other Tools

```bash
# scp — copy files using the same config aliases
scp file.txt the-forge:~/                # local → remote
scp the-forge:~/file.txt .               # remote → local
scp -r dir/ the-forge:~/                 # recursive

# rsync over ssh — better than scp for large/repeat transfers
rsync -avz dir/ the-forge:~/dir/
rsync -avz --delete dir/ the-forge:~/dir/   # mirror

# git uses ssh transparently when remote URL starts with git@
git clone git@github.com:user/repo.git

# run a command and pipe output back
ssh the-forge "tail -100 /var/log/syslog" | grep ERROR
```

---

## Configuration

```bash
# ~/.ssh/config — per-user client config
~/.ssh/config

# system-wide client config
/etc/ssh/ssh_config

# server config (on the remote machine)
/etc/ssh/sshd_config
```

Useful global defaults to put under `Host *`:

```
Host *
    AddKeysToAgent yes
    ServerAliveInterval 60       # keep idle connections alive
    ServerAliveCountMax 3        # disconnect after 3 missed pings
    HashKnownHosts yes           # privacy: hash hostnames in known_hosts
```

---

## Gotchas & Notes

- **HTTPS vs SSH for git remotes.** If `git push` keeps asking for username/password despite SSH being set up, check `git remote -v` — the URL is probably `https://...`. Switch with `git remote set-url origin git@github.com:user/repo.git`.
- **`IdentitiesOnly yes` is important.** Without it, SSH offers every key in the agent, and servers (especially GitHub) may reject you for "too many auth failures" before reaching the right key.
- **Permissions too loose = SSH refuses to use the file.** `~/.ssh` must be `700`, private keys `600`, config `600`. `chmod` them.
- **`ssh-copy-id` won't work over a non-default port without `-p`** — `ssh-copy-id -p 2222 -i key.pub user@host`.
- **First connection to a new host shows a fingerprint prompt.** Verify it matches what the server admin published; type `yes` to add to `known_hosts`.
- **If the host key changes (server rebuilt), SSH refuses to connect** with a scary warning. Remove the old entry: `ssh-keygen -R hostname`.
- **`ed25519` over `RSA`** unless you have a legacy reason. Smaller, faster, modern.
- **The `.pub` file is safe to share.** The file WITHOUT `.pub` is the private key — guard it.
- **Agent forwarding (`-A` / `ForwardAgent yes`) is convenient but risky** — root on the remote can use your loaded keys. Use `ProxyJump` instead when possible.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Wrong key used or not registered on server | `ssh -vT host` to see which key is offered; add `IdentityFile` + `IdentitiesOnly yes` in config |
| Git keeps asking for username/password | Remote is HTTPS, not SSH | `git remote set-url origin git@github.com:user/repo.git` |
| `Bad permissions` / `UNPROTECTED PRIVATE KEY FILE` | File mode too open | `chmod 600 ~/.ssh/keyname` |
| `Host key verification failed` | Server's key changed (or MITM) | Verify legitimately, then `ssh-keygen -R hostname` |
| `Too many authentication failures` | Agent offered too many keys before the right one | Add `IdentitiesOnly yes` for that host |
| `Connection refused` | sshd not running or port blocked | Check server / firewall / `-p` |
| `Connection timed out` | Network or firewall | Check IP, port, firewall rules |
| Passphrase asked every time | Key not added to ssh-agent | `ssh-add ~/.ssh/keyname`, set `AddKeysToAgent yes` |

---

## See Also

- `scp` / `rsync` — file transfer over SSH
- `sftp` — interactive file transfer over SSH
- `mosh` — SSH alternative that survives flaky/mobile connections
- `tailscale` — when you'd rather not expose SSH to the public internet
- `Piping & Redirection` cheatsheet — for piping into/out of `ssh` commands
