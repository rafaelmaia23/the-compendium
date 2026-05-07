# ls

> List directory contents. The command you type more than any other.

**Install:** built-in (coreutils)

---

## Quick Reference

```bash
ls                  # current directory
ls -l               # long format (permissions, size, date)
ls -la              # include hidden files
ls -lh              # human-readable sizes (KB, MB, GB)
ls -lt              # sort by modification time, newest first
ls -lS              # sort by size, largest first
ls -ld dir/         # info about the directory itself, not its contents
```

---

## Common Flags / Options

```bash
# -l => long listing format
ls -l ~

# -a => show hidden files (starting with .)
ls -la ~

# -A => like -a but excludes . and ..
ls -A ~

# -h => human-readable sizes (use with -l)
ls -lh /etc

# -1 => one file per line (one column)
ls -1 /etc

# -d => show directory entry, not contents
ls -ld /etc

# -S => sort by size (largest first)
ls -lSh /var/log

# -t => sort by modification time (newest first)
ls -lt

# -u => sort by access time (use with -t)
ls -ltu

# -c => sort by ctime (status change time)
ls -ltc

# -X => sort by extension
ls -lX /etc

# -r => reverse sort order
ls -ltr             # oldest first

# -R => recursive
ls -lR ~

# -i => show inode number
ls -li /etc

# --hide => hide files matching pattern
ls --hide=*.log /var/log

# --color => colorize output (usually default)
ls --color=auto

# -F => append type indicator (/ for dir, * for executable, @ for symlink)
ls -F

# --full-time => show complete timestamp
ls -l --full-time /etc/
```

---

## Real-World Use Cases

### Find the largest files in a directory

```bash
ls -lShr | tail
```

### See what changed most recently

```bash
ls -lt | head
```

### Count files in a directory

```bash
ls -1 | wc -l       # excludes hidden
ls -1A | wc -l      # includes hidden
```

### List only directories

```bash
ls -d */
```

### List only files (not directories)

```bash
ls -p | grep -v /
```

### Show file sizes including directory totals

```bash
# ls doesn't show directory size — use du
du -sh ~/*
```

---

## Gotchas & Notes

- **`ls` doesn't show the size of a directory's contents** — only the size of the directory entry itself. Use `du -sh dir/` for that.
- **`-a` includes `.` and `..`** which is usually noise. Use `-A` to exclude them.
- **Color output isn't piped by default** — use `--color=always` if you need color when piping to `less -R`.
- **Sorting is case-sensitive by default** — capitals come before lowercase letters.

---

## See Also

- `du` — for actual directory sizes
- `tree` — recursive directory view as a tree
- `exa` / `eza` — modern replacements with more features and better defaults
- `find` — when you need to search, not just list
