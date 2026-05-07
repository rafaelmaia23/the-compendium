# Piping & Redirection

> Connecting commands together and controlling where their input/output goes. The single most powerful idea in shell.

---

## Quick Reference

```bash
cmd1 | cmd2             # pipe stdout of cmd1 into stdin of cmd2
cmd > file              # redirect stdout to file (overwrite)
cmd >> file             # redirect stdout to file (append)
cmd 2> file             # redirect stderr to file
cmd > file 2>&1         # redirect both stdout and stderr to file
cmd &> file             # same as above (bash shorthand)
cmd < file              # use file as stdin
cmd1 && cmd2            # run cmd2 only if cmd1 succeeds
cmd1 || cmd2            # run cmd2 only if cmd1 fails
cmd1 ; cmd2             # run cmd2 after cmd1, regardless
```

---

## Core Concepts

Every process has three standard streams:

| Stream | Number | Default |
|---|---|---|
| **stdin** | 0 | keyboard |
| **stdout** | 1 | terminal |
| **stderr** | 2 | terminal |

Pipes and redirects rewire these. Pipes connect them between processes; redirects send them to files.

---

## Output Redirection

```bash
# overwrite file with stdout
ls > files.txt

# append stdout to file
echo "new line" >> files.txt

# redirect stderr only
cmd 2> errors.txt

# redirect stdout and stderr to different files
cmd > output.txt 2> errors.txt

# redirect both to the same file
cmd > combined.txt 2>&1
cmd &> combined.txt          # bash shorthand
cmd >& combined.txt          # zsh / older bash

# discard output (the void)
cmd > /dev/null
cmd 2> /dev/null
cmd &> /dev/null

# redirect to stderr explicitly
echo "error message" >&2
```

---

## Input Redirection

```bash
# use file as input
sort < unsorted.txt

# heredoc: provide multi-line input inline
cat << EOF
line one
line two
EOF

# herestring: provide a single string as input
grep "pattern" <<< "$variable"
```

---

## Piping

```bash
# basic pipe
cmd1 | cmd2

# pipe through multiple commands
cmd1 | cmd2 | cmd3

# pipe stderr too
cmd1 2>&1 | cmd2
cmd1 |& cmd2                 # bash shorthand

# tee: write to file AND pass through
cmd | tee output.txt
cmd | tee -a output.txt      # append mode
cmd | tee output.txt | cmd2  # save and continue piping

# tee with sudo (write to root-owned file)
echo "config" | sudo tee /etc/file.conf
```

---

## Command Chaining

```bash
# run sequentially regardless of result
cmd1 ; cmd2

# run cmd2 only if cmd1 succeeds (exit code 0)
cmd1 && cmd2

# run cmd2 only if cmd1 fails (exit code != 0)
cmd1 || cmd2

# chain conditions
cmd1 && cmd2 || cmd3        # if cmd1 succeeds run cmd2, else cmd3

# group commands
(cd /tmp && ls)              # subshell — doesn't change your cwd
{ cmd1; cmd2; } > output.txt # group output redirection
```

---

## Background and Job Control

```bash
# run in background
long_command &

# run in background, immune to hangup
nohup long_command &

# bring background job to foreground
fg

# list jobs
jobs

# resume stopped job in background
bg
```

---

## Process Substitution

```bash
# treat command output as a file
diff <(ls dir1) <(ls dir2)

# write to multiple commands
echo "data" | tee >(cmd1) >(cmd2) > /dev/null
```

---

## Real-World Use Cases

### Show top 10 largest files in /etc

```bash
ls -lSh /etc/ | head
```

### Check if a process is running

```bash
ps -ef | grep sshd | grep -v grep
# or just:
pgrep sshd
```

### Top 3 processes by memory

```bash
ps aux --sort=-%mem | head -n 4
```

### Save output and see it at the same time

```bash
make 2>&1 | tee build.log
```

### Count failed login attempts

```bash
grep "authentication failure" /var/log/auth.log | wc -l
```

### Save errors separately while watching output

```bash
long_running_cmd 2> errors.log
```

### Pipe to sudo correctly

```bash
# WRONG — sudo doesn't apply to redirect
sudo echo "text" > /etc/file       # fails with permission denied

# RIGHT — use tee
echo "text" | sudo tee /etc/file
echo "text" | sudo tee -a /etc/file   # append
```

### Compare two directories

```bash
diff <(ls -1 dir1) <(ls -1 dir2)
```

### Find the line count of all .py files

```bash
find . -name "*.py" -exec cat {} + | wc -l
```

### Get unique sorted lines from a file

```bash
sort file.txt | uniq
sort -u file.txt              # same thing
```

### Count occurrences of each value

```bash
cut -d, -f1 data.csv | sort | uniq -c | sort -rn
```

### Run command with output and save it for later

```bash
cmd | tee >(grep ERROR > errors.txt) | less
```

---

## Gotchas & Notes

- **`>` overwrites without warning.** Use `>>` to append. Set `noclobber` (`set -o noclobber`) to require `>|` for overwrite.
- **`sudo cmd > file` doesn't work as expected** — the redirect runs as your user, not root. Use `cmd | sudo tee file`.
- **`2>&1` order matters:** `cmd > file 2>&1` redirects both, but `cmd 2>&1 > file` only redirects stdout (because `2>&1` happens before `>` is set).
- **Pipes only carry stdout by default.** Use `|&` or `2>&1 |` to include stderr.
- **`/dev/null` is the void.** Anything sent there disappears.
- **Pipes run in parallel** — `cmd1 | cmd2` doesn't wait for `cmd1` to finish before starting `cmd2`. They run concurrently with cmd1's output streaming into cmd2.
- **The exit code of a pipe is the exit code of the LAST command** by default. Use `set -o pipefail` to get the first failure.

---

## See Also

- `xargs` — convert stdin into command arguments
- `tee` — split output to multiple destinations
- `grep`, `awk`, `sed` — the classic pipe-friendly text tools
- `jq` — same idea but for JSON
