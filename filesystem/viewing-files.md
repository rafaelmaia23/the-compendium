# Viewing Files

> Reading file contents in the terminal — full files, beginnings, ends, live updates.

**Commands covered:** `cat`, `less`, `more`, `head`, `tail`, `watch`, `nl`

---

## Quick Reference

```bash
cat file                    # dump entire file to stdout
less file                   # paginated viewer (recommended for big files)
head file                   # first 10 lines
tail file                   # last 10 lines
tail -f file                # follow file in real-time (logs)
watch -n 2 command          # rerun command every 2 seconds
```

---

## cat — concatenate and display

```bash
# show file contents
cat file.txt

# show multiple files concatenated
cat file1.txt file2.txt

# show with line numbers
cat -n file.txt

# show line numbers (skip blank lines)
cat -b file.txt

# show non-printing characters (tabs as ^I, line ends as $)
cat -A file.txt

# squeeze multiple blank lines into one
cat -s file.txt

# concatenate files into a new file
cat file1.txt file2.txt > combined.txt

# append to existing file
cat file3.txt >> combined.txt
```

---

## less — paginated viewer

```bash
less file.txt

# follow mode (like tail -f, but inside less)
less +F file.txt

# start at end of file
less +G file.txt

# start at specific line
less +100 file.txt

# case-insensitive search
less -i file.txt

# show line numbers
less -N file.txt

# don't wrap long lines
less -S file.txt
```

### less shortcuts (inside the pager)

| Key | Action |
|---|---|
| `h` | help |
| `q` | quit |
| `Space` / `f` | next page |
| `b` | previous page |
| `Enter` / `j` | next line |
| `k` | previous line |
| `g` | go to start |
| `G` | go to end |
| `/text` | search forward |
| `?text` | search backward |
| `n` | next match |
| `N` | previous match |
| `F` | follow mode (Ctrl+C to exit) |
| `&pattern` | show only lines matching pattern |

---

## head — start of file

```bash
# first 10 lines (default)
head file.txt

# first N lines
head -n 20 file.txt
head -20 file.txt

# first N bytes
head -c 100 file.txt

# all but the last N lines
head -n -5 file.txt
```

---

## tail — end of file

```bash
# last 10 lines (default)
tail file.txt

# last N lines
tail -n 20 file.txt
tail -20 file.txt

# from line N to end
tail -n +5 file.txt

# follow file as it grows (logs)
tail -f file.txt

# follow even if file is rotated/recreated
tail -F file.txt

# follow multiple files
tail -f file1.log file2.log

# follow with timestamp
tail -f file.txt | ts            # requires moreutils

# last N bytes
tail -c 100 file.txt
```

---

## watch — repeat a command

```bash
# rerun command every 2 seconds (default)
watch ls -l

# custom interval (seconds)
watch -n 5 ls -l

# highlight differences between runs
watch -d ls -l

# exit when output changes
watch -g uptime

# beep on error
watch -b "ping -c 1 google.com"

# precise interval (don't drift)
watch -p -n 1 date
```

---

## nl — number lines

```bash
# number all non-blank lines
nl file.txt

# number all lines including blank
nl -ba file.txt
```

---

## Real-World Use Cases

### Tail logs from multiple files at once

```bash
tail -f /var/log/syslog /var/log/auth.log
```

### Watch a directory for changes

```bash
watch -d -n 1 'ls -lt | head'
```

### Read a huge log file without loading it all

```bash
less /var/log/big.log
# then use / to search
```

### Show middle of a file (lines 100-150)

```bash
sed -n '100,150p' file.txt
# or
head -n 150 file.txt | tail -n 51
```

### Live-monitor a command's output

```bash
watch -n 1 'df -h | grep /dev/sda'
```

### Get just the first/last line of a file

```bash
head -n 1 file.txt
tail -n 1 file.txt
```

### Read a compressed log without extracting

```bash
zcat file.log.gz | less
zless file.log.gz       # same thing
```

---

## Gotchas & Notes

- **`cat` of a huge file fills your terminal** — use `less` for anything you can't see in one screen.
- **`tail -f` doesn't survive log rotation** — use `tail -F` for files that get rotated (most logs).
- **`watch` doesn't expand shell features by default** — wrap complex commands in quotes: `watch 'ls | grep foo'`.
- **`cat file | grep` is "useless use of cat"** — just `grep pattern file`. Same for `cat | wc`, etc.
- **`less` is the pager `man` uses** — same shortcuts work in both.
- **For binary files use `xxd` or `hexdump`** — `cat` will mangle your terminal.

---

## See Also

- `bat` — modern replacement for `cat` with syntax highlighting
- `grep` — search instead of just viewing
- `most` — alternative pager with multi-window support
- `multitail` — like `tail -f` but for multiple files in a split view
