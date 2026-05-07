# sudo & su — Running as Root

> Elevating privileges to run commands as another user, usually root.

---

## Quick Reference

```bash
sudo command            # run command as root
sudo -u user command    # run command as another user
sudo -i                 # interactive root shell (loads root's env)
sudo -s                 # shell as root (keeps your env)
sudo su                 # switch to root user (your password)
su                      # switch to root user (root's password)
su - user               # switch to user with their environment
sudo !!                 # rerun previous command with sudo
```

---

## Core Concepts

- **`sudo`** — run a single command as another user (default: root). Requires the user to be in the `sudo` (Debian/Ubuntu) or `wheel` (RHEL/Fedora) group, and prompts for **your** password.
- **`su`** — switch user. Spawns a shell as another user. Prompts for the **target user's** password (root's password by default).
- **`sudo su`** — common combo: use sudo (your password) to become root via su.

---

## sudo

```bash
# run single command as root
sudo apt update

# run as another user
sudo -u alice command

# run a shell as root, keeping your environment
sudo -s

# run a login shell as root (loads root's profile, env, cwd)
sudo -i

# preserve your environment variables
sudo -E command

# execute without prompting (fails if password needed)
sudo -n command

# stay-alive: extend sudo timeout without running anything
sudo -v

# drop sudo timeout (require password again next time)
sudo -k

# rerun previous command with sudo
sudo !!

# edit a file with the right privileges (uses $EDITOR safely)
sudo -e /etc/hosts
sudoedit /etc/hosts
```

---

## su

```bash
# switch to root (need root's password)
su

# switch to root with login shell (loads /root environment)
su -
su -l
su --login

# switch to another user
su - alice

# run single command as another user via su
su -c "command" alice

# return to original user
exit
# or Ctrl+D
```

---

## Password Management

```bash
# change your own password
passwd

# change another user's password (root only)
sudo passwd alice

# set or change root's password (often needed on Ubuntu)
sudo passwd root

# lock a user's account
sudo passwd -l alice

# unlock
sudo passwd -u alice

# expire password (force change at next login)
sudo passwd -e alice
```

---

## sudoers — configuring sudo

Never edit `/etc/sudoers` directly. Always use `visudo` (it validates syntax to prevent lockout):

```bash
sudo visudo

# edit a file in /etc/sudoers.d/
sudo visudo -f /etc/sudoers.d/myrules
```

### Common sudoers rules

```bash
# user can run all commands as anyone
alice ALL=(ALL:ALL) ALL

# user can run all commands without password
alice ALL=(ALL) NOPASSWD: ALL

# user can run only specific commands
alice ALL=(root) /usr/bin/systemctl restart nginx

# group can sudo (members of "developers" group)
%developers ALL=(ALL) ALL

# user can run as another non-root user
deploy ALL=(www-data) NOPASSWD: /usr/bin/php

# longer timeout (keep sudo authenticated for 60 minutes)
Defaults timestamp_timeout=60

# never timeout (dangerous)
Defaults timestamp_timeout=-1
```

---

## Group Membership

```bash
# add user to sudo group (Ubuntu/Debian)
sudo usermod -aG sudo alice

# add user to wheel group (RHEL/Fedora)
sudo usermod -aG wheel alice

# show user's groups
groups alice
id alice

# user must log out and back in for group changes to take effect
```

---

## Real-World Use Cases

### Forgot sudo on a command

```bash
apt update              # E: permission denied
sudo !!                 # rerun with sudo
```

### Edit a system file safely

```bash
sudo -e /etc/nginx/nginx.conf
# safer than `sudo vim` — uses temp file, validates on save
```

### Run a long pipeline with sudo correctly

```bash
# WRONG — only the first command runs as root
sudo cat /etc/shadow | grep alice

# RIGHT options:
sudo cat /etc/shadow | grep alice          # actually works because grep doesn't need root
sudo bash -c "cat /etc/shadow | grep alice"
sudo sh -c 'cat /etc/shadow | grep alice'

# WRONG — redirect runs as your user
sudo echo "text" > /etc/file               # permission denied

# RIGHT — use tee
echo "text" | sudo tee /etc/file
echo "text" | sudo tee -a /etc/file        # append
```

### Switch to a service account

```bash
sudo -u www-data bash
# or
sudo -iu www-data
```

### Run a command as another user with their environment

```bash
sudo -iu alice command
```

### Become root for several commands

```bash
sudo -i                 # interactive root shell
# do stuff
exit
```

### Check what you can sudo

```bash
sudo -l                 # list allowed sudo commands for your user
```

---

## Gotchas & Notes

- **`sudo` redirects don't apply to root.** `sudo cmd > file` runs `cmd` as root but the redirect happens as your user. Use `cmd | sudo tee file`.
- **`sudo su` vs `sudo -i`** — both give you a root shell, but `sudo -i` properly sets up the root environment (PATH, HOME, etc). Prefer `sudo -i`.
- **`su` without `-`** keeps the previous user's environment (PATH, HOME), which is usually NOT what you want and can be surprising.
- **Ubuntu disables root login by default.** `su` without setting a root password first will fail. Use `sudo -i` instead, or run `sudo passwd root` to set one.
- **Group changes need a new login session** to take effect. `newgrp groupname` is a workaround.
- **`sudo` caches authentication for ~5 minutes** by default. Adjust with `Defaults timestamp_timeout` in sudoers.
- **Always use `visudo`, never edit `/etc/sudoers` directly.** A syntax error can lock you out of sudo entirely.
- **`NOPASSWD` is convenient but risky.** Anyone who compromises your account gets root with no challenge.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `user is not in the sudoers file` | Not in sudo/wheel group | `sudo usermod -aG sudo username` (from a root session) |
| `su: Authentication failure` | Wrong password (root password isn't set on Ubuntu) | Use `sudo -i` instead, or `sudo passwd root` first |
| `sudo: no tty present` | Running from cron/script without TTY | Configure `NOPASSWD` for that command |
| Command works but can't write file | Redirect runs as your user | `cmd | sudo tee file` |

---

## See Also

- `visudo` — safe sudoers editor
- `usermod`, `useradd`, `userdel` — user management
- `id`, `groups`, `whoami` — identity inspection
- `chmod`, `chown` — when you'd rather fix permissions than escalate
