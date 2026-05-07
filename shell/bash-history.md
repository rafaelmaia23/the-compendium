# Bash History

> Recall, search, and rerun previous commands. The history is a productivity multiplier once you actually use it.

---

## Quick Reference

```bash
history                 # show all commands in history
!!                      # rerun last command
!N                      # rerun command number N
!-N                     # rerun N commands ago
!string                 # rerun last command starting with "string"
!?string                # rerun last command containing "string"
Ctrl+R                  # interactive reverse search
sudo !!                 # rerun last command with sudo
```

---

## Viewing History

```bash
# show all history
history

# show last N commands
history 20

# search history with grep
history | grep ssh

# clear history (current session)
history -c

# remove a specific entry
history -d 100

# remove a range of entries
history -d 100 200

# write current session history to file
history -w
```

---

## Recalling Commands (Event Designators)

```bash
# rerun last command
!!

# rerun command number N (from history)
!100

# rerun command N positions back
!-1                     # same as !!
!-5                     # 5 commands ago

# rerun last command starting with prefix
!ssh                    # last command starting with "ssh"

# rerun last command containing string
!?error?                # last command containing "error"

# print without executing (great for safety check)
!100:p                  # show command #100, don't run
!ssh:p                  # show last ssh command, don't run

# then rerun what you just printed
!!
```

---

## Reusing Parts of Previous Commands

```bash
# !$  => last argument of previous command
ls /etc/hosts
cat !$                  # cat /etc/hosts

# !^  => first argument of previous command
mv file1.txt file2.txt
ls !^                   # ls file1.txt

# !*  => all arguments of previous command
ls a.txt b.txt c.txt
rm !*                   # rm a.txt b.txt c.txt

# !!:N => Nth word of previous command (0 = command itself)
echo one two three
echo !!:2               # echo two

# Alt+. (or Esc, .) => insert last argument (interactive)
```

---

## Search and Edit

```bash
# interactive reverse search
Ctrl+R                  # then start typing
Ctrl+R                  # press again to find next older match
Ctrl+G                  # cancel search
Enter                   # run the matched command
Right arrow / End       # edit the matched command before running

# forward search (after reverse search opens)
Ctrl+S                  # may need: stty -ixon to enable
```

---

## Substitution

```bash
# replace first occurrence of "old" with "new" in last command
^old^new

# replace all occurrences (more flexible syntax)
!!:gs/old/new/

# Example
echo hello world
^hello^goodbye          # echo goodbye world
```

---

## Configuration

History behavior is controlled by environment variables, usually set in `~/.bashrc`:

```bash
# how many commands to keep in memory (current session)
HISTSIZE=10000

# how many commands to save to the history file
HISTFILESIZE=20000

# location of history file
HISTFILE=~/.bash_history

# don't store duplicate consecutive commands
HISTCONTROL=ignoredups

# also ignore commands starting with a space (good for sensitive commands)
HISTCONTROL=ignoreboth          # = ignoredups + ignorespace

# erase ALL duplicates, not just consecutive
HISTCONTROL=erasedups

# don't store specific commands
HISTIGNORE="ls:cd:pwd:exit:history"

# add timestamps to history
HISTTIMEFORMAT="%F %T  "        # 2024-12-30 15:45:30

# append to history file instead of overwriting (important with multiple sessions)
shopt -s histappend

# write each command immediately (instead of at shell exit)
PROMPT_COMMAND='history -a'
```

### Make changes persistent

```bash
# add to ~/.bashrc
echo 'HISTTIMEFORMAT="%F %T  "' >> ~/.bashrc
echo 'HISTSIZE=10000' >> ~/.bashrc
echo 'HISTFILESIZE=20000' >> ~/.bashrc

# reload
source ~/.bashrc
```

---

## Real-World Use Cases

### Rerun the last command with sudo

```bash
apt update              # oops, forgot sudo
sudo !!
```

### Find a complex command you typed last week

```bash
history | grep -i "rsync"
```

### Edit the last command before rerunning

```bash
# press up arrow, edit, enter
# or use fc:
fc                      # opens last command in $EDITOR
```

### Stop sensitive commands from being saved

```bash
# prefix with a space (requires HISTCONTROL=ignorespace)
 mysql -uroot -psecretpass
```

### Run multiple recent commands

```bash
history | tail
# pick the ones you want
!105
!107
```

### Reuse the previous command's last argument

```bash
mkdir -p /long/path/to/some/directory
cd !$
```

### Search history with fzf (if installed)

```bash
# interactive fuzzy search through history
Ctrl+R                  # if fzf is integrated, much better than default
```

---

## Gotchas & Notes

- **History isn't shared between sessions in real-time** unless you configure it. Each terminal writes to the file at exit by default.
- **`HISTCONTROL=ignorespace`** lets you skip history by prefixing a command with a space. Useful for passwords/secrets.
- **`history -c` doesn't clear the file** — only the current session memory. Use `> ~/.bash_history` to also clear the file.
- **`!!` and friends are dangerous** — always use `:p` to preview before running unfamiliar history substitutions.
- **`Ctrl+R` is your best friend.** Most underused keyboard shortcut in bash.
- **Install `fzf`** for vastly better history search (`Ctrl+R` becomes fuzzy and visual).
- **Zsh has more powerful history features** — if you switch to zsh, look up `HIST_*` options.

---

## See Also

- `fc` — fix command (edit and rerun history entries)
- `fzf` — fuzzy finder, supercharges Ctrl+R
- `atuin` — fancy SQLite-backed shell history with sync
- `Keyboard Shortcuts` cheatsheet — for related bindings
