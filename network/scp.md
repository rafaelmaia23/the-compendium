# scp

> Secure copy — transfer files between local and remote machines over SSH. Same auth, same keys, same `~/.ssh/config` aliases as `ssh`.

**Docs:** [man.openbsd.org/scp](https://man.openbsd.org/scp) | **Install:** built-in (`openssh-client`)

---

## Quick Reference

```bash
scp file.txt host:                       # local → remote home dir
scp file.txt host:~/path/                # local → remote specific path
scp host:~/file.txt .                    # remote → local
scp -r dir/ host:~/                      # recursive (whole directory)
scp -P 2222 file.txt host:               # non-default port (capital P!)
scp host1:file.txt host2:                # remote → remote
scp -i ~/.ssh/keyname file.txt host:     # use specific key
```

---

## Core Concepts

- **`scp` rides on SSH.** Anything in `~/.ssh/config` (aliases, keys, ports, users) just works — no extra setup.
- **Direction is determined by the colon.** `host:path` is remote; no colon means local. Source comes first, destination last (like `cp`).
- **Trailing slash on the source matters with `-r`** in some implementations, less so for scp than rsync — but be explicit to avoid surprises.
- **`scp` is being deprecated** in favor of `sftp` and `rsync` for new use cases. Still ubiquitous and fine for quick one-off transfers.

---

## Syntax

```
scp [OPTIONS] [[user@]host1:]source ... [[user@]host2:]target
```

- Source(s) can be one or many; target is always last
- `host` can be a real hostname, IP, or an alias from `~/.ssh/config`
- `user@` is optional if the user is set in your config or matches your local user

---

## Common Flags / Options

```bash
# -r => recursive (copy directories)
scp -r dir/ host:~/

# -P => port (CAPITAL P — lowercase -p means "preserve timestamps")
scp -P 2222 file.txt host:

# -p => preserve modification times, access times, modes
scp -p file.txt host:

# -i => use specific identity (private key)
scp -i ~/.ssh/keyname file.txt host:

# -v / -vv / -vvv => verbose (debug auth/transfer issues)
scp -v file.txt host:

# -q => quiet (no progress meter, no warnings)
scp -q file.txt host:

# -C => enable compression (good for slow links and text)
scp -C bigfile.log host:

# -l => limit bandwidth (Kbit/s)
scp -l 1000 bigfile host:

# -3 => route remote-to-remote through your local machine
scp -3 host1:file host2:

# -O => use legacy SCP protocol (needed for some old servers)
scp -O file.txt oldhost:

# -o => override an SSH config option inline
scp -o "StrictHostKeyChecking=no" file.txt host:
```

---

## Real-World Use Cases

### Send a single file to a server (using config alias)

```bash
# uses ~/.ssh/config — no need for user@, port, or -i
scp backup.sql the-forge:~/
```

### Pull a file down from a server

```bash
scp the-forge:/var/log/nginx/access.log .
```

### Copy an entire directory

```bash
# everything inside dir/ goes into ~/dir/ on the remote
scp -r dir/ the-forge:~/
```

### Send to a specific path with a new name

```bash
scp config.yml the-forge:/etc/myapp/config.yml
# (assumes you have write permission — otherwise scp to home, then sudo mv)
```

### Multiple files in one go

```bash
scp file1.txt file2.txt file3.txt the-forge:~/uploads/
```

### Glob from remote

```bash
# pull all .log files — quote the remote pattern so the LOCAL shell doesn't expand it
scp 'the-forge:/var/log/*.log' ./logs/
```

### Copy between two remote servers (without staging locally)

```bash
# -3 routes through your machine (slower but works through firewalls)
scp -3 host1:~/file.txt host2:~/

# without -3, scp tries to make host1 talk to host2 directly (rarely works)
```

### Non-default SSH port (one-off, no config entry)

```bash
# capital P — easy to forget
scp -P 2222 file.txt user@host:
```

### Preserve timestamps and permissions

```bash
scp -p config.yml the-forge:/etc/myapp/
```

### Copy to a path requiring sudo on the remote

```bash
# scp can't sudo — copy to home first, then move with ssh
scp file.conf the-forge:~/
ssh the-forge "sudo mv ~/file.conf /etc/myapp/ && sudo chown root: /etc/myapp/file.conf"
```

---

## Combining with Other Tools

```bash
# tar + ssh: better than scp for many small files (one stream, less overhead)
tar czf - dir/ | ssh the-forge "tar xzf - -C ~/dest/"

# tar + ssh going the other way
ssh the-forge "tar czf - ~/dir" | tar xzf - -C ./

# pipe a command's output straight to a remote file
mysqldump db | ssh the-forge "cat > ~/backup.sql"

# loop over hosts
for host in web1 web2 web3; do
    scp config.yml "$host:/tmp/"
done
```

---

## Configuration

`scp` has no config file of its own — it inherits everything from `~/.ssh/config`. So:

```
Host the-forge
    HostName 123.45.67.89
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/oracle_forge
    IdentitiesOnly yes
```

…lets you write `scp file.txt the-forge:~/` instead of `scp -P 22 -i ~/.ssh/oracle_forge file.txt ubuntu@123.45.67.89:~/`.

---

## Gotchas & Notes

- **`-P` for port, NOT `-p`.** Capital P is port; lowercase p preserves timestamps. `ssh` uses lowercase `-p` — easy to mix up.
- **`scp` doesn't sync — it copies.** No "only changed files" logic. If you need that, use `rsync`.
- **No progress for many small files** — scp shows progress per-file, so 10,000 tiny files = 10,000 progress meters and a slow transfer. Use `tar | ssh` or `rsync` instead.
- **No resume on interrupted transfers.** If a 5GB file fails at 4GB, scp restarts from zero. `rsync --partial --progress` is much better for big transfers.
- **The colon is what makes a path "remote".** `scp file host` (no colon) silently copies the file to a LOCAL file named `host`. Easy mistake.
- **OpenSSH 9.0+ uses SFTP under the hood by default.** Most servers handle this fine, but very old servers may need `-O` to fall back to legacy SCP protocol.
- **scp can't do partial directory contents elegantly** — `scp -r dir/ host:` vs `scp -r dir host:` differs across versions. When in doubt, test with `--dry-run`-style verification (or just use rsync).
- **Wildcards on the remote side** are expanded by the REMOTE shell — quote them or your local shell will mangle them: `scp 'host:/var/log/*.log' .`

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Same as ssh — wrong key offered | Check `~/.ssh/config`; test with `ssh -vT host` first |
| `scp: ... : No such file or directory` | Path doesn't exist on the remote, or you typo'd | `ssh host "ls path"` to verify |
| Local file named `host` appeared | Forgot the colon — `scp file host` is local copy | `scp file host:` (note trailing colon) |
| `scp: ... protocol error` on new OpenSSH | Old server doesn't speak SFTP | Add `-O` for legacy SCP protocol |
| Transfer is painfully slow | Many small files | Use `tar czf - dir/ \| ssh host "tar xzf - -C dest/"` or `rsync` |
| Can't write to destination | Need sudo on remote | `scp` to `~`, then `ssh host "sudo mv ..."` |
| `Host key verification failed` | Server key changed or unknown | Same as ssh: `ssh-keygen -R hostname`, then reconnect |

---

## See Also

- `ssh` cheatsheet — auth, config, and aliases that scp inherits
- `rsync` — better for large transfers, syncing, partial updates, deletions
- `sftp` — interactive file transfer over SSH (good for browsing remote dirs)
- `tar | ssh` — fastest way to ship many small files in one stream
