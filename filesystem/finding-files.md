# Finding Files

> Locating files on the filesystem by name, type, size, time, or content.

**Commands covered:** `find`, `locate` / `plocate`, `which`, `whereis`

---

## Quick Reference

```bash
# fast search by name (uses index)
locate filename

# powerful search by name (live filesystem walk)
find /path -name "pattern"

# find executable in $PATH
which command

# common find recipes
find . -name "*.log"                    # by name
find . -type f -size +100M              # files over 100MB
find . -type f -mtime -7                # modified in last 7 days
find . -name "*.tmp" -delete            # find and delete
```

---

## Core Concepts

- **`locate` is fast but stale** — searches a pre-built database (`updatedb` runs daily). Won't find files created today unless you update.
- **`find` is slow but live** — walks the actual filesystem. Always current.
- **Use `locate` for "where is X"**, use `find` for "give me all files matching criteria".

---

## locate / plocate

```bash
# update the index (need sudo)
sudo updatedb

# basic search (pattern is wrapped in *...* automatically)
locate filename

# case-insensitive
locate -i Filename

# exact match (no wildcards added)
locate -r '/exactname$'

# search by basename only (ignores directory part)
locate -b filename

# regex search
locate -r 'regex_pattern'

# verify files still exist (filters out deleted)
locate -e filename

# count matches instead of listing
locate -c filename

# limit number of results
locate -n 10 filename
```

---

## find — basic syntax

```
find [path] [options] [tests] [actions]
```

```bash
# find everything in current directory and below
find .

# find in specific path
find /var/log

# find in multiple paths
find /etc /var -name "*.conf"
```

---

## find — by name

```bash
# exact name
find . -name "file.txt"

# wildcards (quote them!)
find . -name "*.log"

# case-insensitive
find . -iname "*.JPG"

# regex on full path
find . -regex ".*\.\(jpg\|png\)$"

# exclude pattern
find . -name "*.log" -not -name "*.old.log"
```

---

## find — by type

```bash
# -type values:
#   f  regular file
#   d  directory
#   l  symbolic link
#   s  socket
#   p  named pipe (FIFO)
#   b  block device
#   c  character device

find . -type f                  # only files
find . -type d                  # only directories
find . -type l                  # only symlinks
```

---

## find — by size

```bash
# exact size
find . -size 1M

# larger than
find . -size +100M

# smaller than
find . -size -1k

# units: c (bytes), k (KB), M (MB), G (GB)

# files between 10MB and 100MB
find . -size +10M -size -100M
```

---

## find — by time

```bash
# -mtime: modification time (in days)
find . -mtime -7        # modified in last 7 days
find . -mtime +30       # modified more than 30 days ago
find . -mtime 0         # modified today

# -atime: access time
# -ctime: status change time

# -mmin: modification time in minutes
find . -mmin -60        # modified in last hour

# newer than another file
find . -newer reference.txt
```

---

## find — by ownership and permissions

```bash
# by owner
find . -user alice

# by group
find . -group developers

# by permission (exact)
find . -perm 644

# by permission (at least these bits set)
find . -perm -u+w

# files writable by anyone (security check)
find / -type f -perm -o+w 2>/dev/null

# SUID files (security audit)
find / -type f -perm -4000 2>/dev/null
```

---

## find — actions

```bash
# print (default)
find . -name "*.log" -print

# print with null delimiter (safe for filenames with spaces)
find . -name "*.log" -print0

# delete
find . -name "*.tmp" -delete

# execute command on each result ({} is replaced by the file)
find . -name "*.log" -exec ls -lh {} \;

# execute once with all results (faster)
find . -name "*.log" -exec ls -lh {} +

# interactive: prompt before each command
find . -name "*.log" -ok rm {} \;

# show file info
find . -name "*.log" -ls
```

---

## which / whereis / type

```bash
# show path of executable in $PATH
which python

# show all matches in $PATH
which -a python

# show binary, source, and man page locations
whereis python

# show what kind of command this is (alias, builtin, function, file)
type ls
type cd
type ll
```

---

## Real-World Use Cases

### Find and delete all `.DS_Store` files

```bash
find . -name ".DS_Store" -delete
```

### Find biggest files in current directory tree

```bash
find . -type f -exec du -h {} + | sort -rh | head
```

### Find files modified in the last hour

```bash
find . -type f -mmin -60
```

### Find empty files and directories

```bash
find . -type f -empty
find . -type d -empty
```

### Find and compress old log files

```bash
find /var/log -name "*.log" -mtime +30 -exec gzip {} \;
```

### Find files by content (combine with grep)

```bash
find . -type f -name "*.py" -exec grep -l "TODO" {} +
# or just use grep -r
grep -rl "TODO" --include="*.py" .
```

### Find broken symlinks

```bash
find . -type l ! -exec test -e {} \; -print
```

### Find duplicates by name

```bash
find . -type f -printf "%f\n" | sort | uniq -d
```

### Recursively change permissions on files only (not dirs)

```bash
find . -type f -exec chmod 644 {} +
find . -type d -exec chmod 755 {} +
```

### Skip certain directories (like node_modules)

```bash
find . -path ./node_modules -prune -o -name "*.js" -print
```

---

## Gotchas & Notes

- **Always quote glob patterns:** `find . -name "*.log"` not `find . -name *.log`. Otherwise the shell expands the glob before `find` sees it.
- **`-delete` must come AFTER other tests** — `find . -delete -name "*.log"` deletes everything.
- **`-exec ... \;`** runs once per file. **`-exec ... +`** batches them. Use `+` when possible (much faster).
- **`locate` doesn't see new files** until `updatedb` runs (usually nightly via cron).
- **`find /` will hit `/proc`, `/sys`, etc.** — redirect stderr (`2>/dev/null`) or use `-xdev` to stay on one filesystem.
- **`fd` is a modern alternative to `find`** with saner defaults and better performance. Worth installing.

---

## See Also

- `fd` — modern, faster, friendlier alternative to `find`
- `grep -r` — when you want to search file contents, not names
- `ripgrep` (`rg`) — much faster recursive grep
- `fzf` — fuzzy finder, often combined with `find` or `fd`
