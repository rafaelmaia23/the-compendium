# File Timestamps & Date

> Working with file timestamps and the system date.

**Commands covered:** `stat`, `touch`, `date`, `cal`, `ls -l/-lt/-lu/-lc`

---

## Quick Reference

```bash
stat file               # show all timestamps and metadata
ls -l                   # show modification time (mtime)
ls -lu                  # show access time (atime)
ls -lc                  # show change time (ctime)
ls -l --full-time       # show complete timestamp
touch file              # update both atime and mtime to now
date                    # show current date/time
cal                     # show this month's calendar
```

---

## Core Concepts

Linux files have three timestamps:

| Timestamp | Name | Updated when... |
|---|---|---|
| **atime** | access time | file is read |
| **mtime** | modification time | file contents change |
| **ctime** | change time | file metadata changes (perms, owner, etc.) |

There's no "creation time" on most Linux filesystems (ext4 has `btime` / `crtime` but few tools use it — see `stat -c %w file`).

---

## Viewing Timestamps

```bash
# show all timestamps for a file
stat file.txt

# show specific timestamp via format
stat -c %y file.txt     # mtime (human-readable)
stat -c %x file.txt     # atime
stat -c %z file.txt     # ctime
stat -c %w file.txt     # btime (creation, if supported)

# ls variants
ls -l file              # mtime (default)
ls -lu file             # atime
ls -lc file             # ctime

# full timestamp (with seconds and timezone)
ls -l --full-time file
```

---

## touch — modify timestamps

```bash
# create empty file or update both atime and mtime to now
touch file.txt

# only update access time
touch -a file.txt

# only update modification time
touch -m file.txt

# don't create file if missing (only update existing)
touch -c file.txt

# set timestamp to specific date
touch -d "2024-10-31 15:45:30" file.txt
touch -d "yesterday" file.txt
touch -d "2 hours ago" file.txt
touch -d "next Friday" file.txt

# set timestamp using [[CC]YY]MMDDhhmm[.ss] format
touch -t 202412301530.45 file.txt

# match timestamps from another file
touch file.txt -r reference.txt
```

---

## Sorting by Time with ls

```bash
# sort by mtime, newest first (default with -t)
ls -lt

# sort by mtime, oldest first
ls -ltr

# sort by atime
ls -ltu

# sort by ctime
ls -ltc

# combine with --full-time for precision
ls -lt --full-time
```

---

## date — current date and time

```bash
# default format
date

# custom format (see man strftime)
date "+%Y-%m-%d %H:%M:%S"
date "+%Y-%m-%d"        # 2024-12-30
date "+%H:%M"           # 15:45
date "+%A, %B %d"       # Monday, December 30

# UTC time
date -u

# set system date (requires root)
sudo date --set="2 OCT 2024 18:00:00"
sudo date -s "2024-10-02 18:00:00"

# epoch (seconds since 1970)
date +%s
date -d @1735574400     # convert epoch to date

# date arithmetic
date -d "tomorrow"
date -d "yesterday"
date -d "1 week ago"
date -d "2024-12-25 + 30 days"

# day of week for a date
date -d "2025-01-01" +%A

# ISO 8601 format
date -Iseconds          # 2024-12-30T15:45:30+00:00
```

---

## Common date format specifiers

| Specifier | Output | Example |
|---|---|---|
| `%Y` | Year (4 digit) | 2024 |
| `%y` | Year (2 digit) | 24 |
| `%m` | Month (number) | 12 |
| `%B` | Month (full name) | December |
| `%b` | Month (short name) | Dec |
| `%d` | Day of month | 30 |
| `%H` | Hour (24h) | 15 |
| `%I` | Hour (12h) | 03 |
| `%M` | Minute | 45 |
| `%S` | Second | 30 |
| `%A` | Weekday (full) | Monday |
| `%a` | Weekday (short) | Mon |
| `%s` | Unix epoch | 1735574400 |
| `%Z` | Timezone | UTC |

---

## cal — calendar

```bash
# this month
cal

# specific year
cal 2025

# specific month and year
cal 7 2025

# previous, current, and next month
cal -3

# whole year
cal -y

# Monday as first day of week
cal -m

# highlight today (default in most distros)
cal
```

---

## Real-World Use Cases

### Find files modified today

```bash
find . -type f -mtime 0
```

### Make a file look "old" for testing

```bash
touch -d "2020-01-01" oldfile.txt
```

### Timestamp a backup file

```bash
cp config.yml config.yml.$(date +%Y%m%d-%H%M%S).bak
```

### Show how long ago a file was modified

```bash
stat -c '%y' file.txt
# or, more useful:
date -d "$(stat -c '%y' file.txt)" +%s    # epoch
echo "$(( $(date +%s) - $(date -d "$(stat -c '%y' file.txt)" +%s) )) seconds ago"
```

### Reset all timestamps in a directory to now

```bash
find . -exec touch {} +
```

### Sort files by access time (find recently-read files)

```bash
ls -ltu | head
```

### Generate timestamped filename in a script

```bash
LOGFILE="backup-$(date +%Y%m%d-%H%M%S).log"
```

---

## Gotchas & Notes

- **No "creation time" on most Linux** — ext4 has it (`btime`), but most tools don't show it. Use `stat -c %w file` to check.
- **atime updates are often disabled** for performance (`noatime` mount option). Don't rely on it for "last accessed".
- **ctime ≠ creation time** — it's "change time" (metadata changes). Confusingly named.
- **`touch` creates files by default** — use `-c` if you only want to update existing ones.
- **`date` formatting is identical to C's `strftime`** — see `man strftime` for the full list.
- **`date -d` parses many natural-language strings** — `"yesterday"`, `"next Tuesday"`, `"3 weeks ago"` all work.

---

## See Also

- `stat` — detailed file metadata
- `find` — search by time-based criteria (`-mtime`, `-atime`, `-ctime`, `-mmin`)
- `ts` (from `moreutils`) — add timestamps to lines of stdin
