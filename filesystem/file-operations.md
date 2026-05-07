# File Operations

> Creating, copying, moving, and deleting files and directories. The bread and butter of shell work.

**Commands covered:** `touch`, `mkdir`, `cp`, `mv`, `rm`, `shred`

---

## Quick Reference

```bash
touch file.txt              # create empty file (or update timestamp)
mkdir dir/                  # create directory
mkdir -p a/b/c              # create nested directories
cp src dst                  # copy file
cp -r src/ dst/             # copy directory recursively
mv old new                  # rename or move
rm file                     # delete file
rm -r dir/                  # delete directory recursively
rm -rf dir/                 # force delete, no prompts (DANGEROUS)
```

---

## touch — create / update files

```bash
# create empty file (or update timestamp if exists)
touch file.txt

# create multiple files at once
touch file1.txt file2.txt file3.txt

# create files with brace expansion
touch file{1..10}.txt

# update only access time
touch -a file.txt

# update only modification time
touch -m file.txt

# set specific timestamp [[CC]YY]MMDDhhmm[.ss]
touch -t 202412301530.45 file.txt

# set timestamp with human-readable date
touch -d "2024-10-31 15:45:30" file.txt

# match timestamp of another file
touch file.txt -r reference.txt

# don't create file if it doesn't exist (only update)
touch -c file.txt
```

---

## mkdir — create directories

```bash
# create single directory
mkdir mydir

# create nested directories (no error if parents exist)
mkdir -p a/b/c/d

# create with specific permissions
mkdir -m 755 mydir

# create multiple directories
mkdir dir1 dir2 dir3

# brace expansion for structured creation
mkdir -p project/{src,tests,docs}
mkdir -p project/{src/{main,utils},tests}
```

---

## cp — copy files and directories

```bash
# copy file
cp src.txt dst.txt

# copy file to directory (keeps original name)
cp file.txt dir/

# copy file into directory with new name
cp file.txt dir/newname.txt

# copy directory recursively
cp -r srcdir/ dstdir/

# interactive: prompt before overwrite
cp -i src dst

# preserve attributes (mode, ownership, timestamps)
cp -p src dst

# preserve everything (links, attrs, etc.)
cp -a src dst

# verbose (show what's being copied)
cp -v src dst

# only copy if source is newer
cp -u src dst

# don't overwrite existing files
cp -n src dst

# copy multiple sources to a directory
cp file1 file2 dir1/ destination/

# follow symlinks (copy the file, not the link)
cp -L symlink dst

# preserve symlinks (copy the link itself)
cp -P symlink dst
```

---

## mv — move and rename

```bash
# rename
mv old.txt new.txt

# move file to directory
mv file.txt dir/

# move and rename
mv file.txt dir/newname.txt

# interactive: prompt before overwrite
mv -i src dst

# don't overwrite
mv -n src dst

# only move if source is newer
mv -u src dst

# verbose
mv -v src dst

# move multiple files
mv file1 file2 dir1/ destination/

# create backup of overwritten files
mv -b src dst       # creates dst~
```

---

## rm — delete

```bash
# remove file
rm file.txt

# verbose (show what's being deleted)
rm -v file.txt

# interactive: prompt before each deletion
rm -i file.txt

# remove directory recursively
rm -r dir/

# force: ignore non-existent files, never prompt
rm -f file.txt

# the dangerous combo: recursive + force, no prompts
rm -rf dir/

# safer: prompt once for big operations
rm -rI dir/         # prompts once if 3+ files or recursive

# preserve root (default behavior, but explicit)
rm --preserve-root /
```

---

## shred — secure deletion

```bash
# overwrite file 3 times (default) and delete
shred -u file.txt

# verbose, with custom number of passes
shred -vu -n 10 file.txt

# overwrite, then zero out, then delete
shred -vuz file.txt

# secure delete with 100 rounds (paranoid)
shred -vu -n 100 file.txt
```

---

## Real-World Use Cases

### Initialize a project structure

```bash
mkdir -p myproject/{src,tests,docs,scripts}
touch myproject/{README.md,.gitignore,LICENSE}
```

### Backup a file before editing

```bash
cp -p config.yml config.yml.bak
```

### Move all .jpg files to a folder

```bash
mkdir -p images/
mv *.jpg images/
```

### Copy directory preserving everything (good for backups)

```bash
cp -av source/ destination/
```

### Remove all files of a type recursively

```bash
# preview first with find
find . -name "*.tmp"
# then delete
find . -name "*.tmp" -delete
```

### Empty a directory but keep it

```bash
rm -rf mydir/*       # leaves mydir itself
rm -rf mydir/{*,.*}  # also removes hidden files (careful with . and ..)
```

---

## Gotchas & Notes

- **`rm` doesn't move to trash** — it's permanent. There's no undo.
- **`rm -rf /` is catastrophic.** Modern `rm` blocks this with `--preserve-root` by default, but `rm -rf $UNSET_VAR/` is the real danger — if the variable is empty, it becomes `rm -rf /`.
- **`mv` across filesystems is actually copy + delete** — interruptible mid-way, can leave partial files.
- **`cp` without `-p` resets timestamps** to "now" on the destination.
- **`mkdir -p` doesn't fail if directory exists** — useful in scripts where you don't care.
- **Always quote variables in destructive commands:** `rm -rf "$dir"` not `rm -rf $dir`.
- **Use `trash-cli`** (`sudo apt install trash-cli`) if you want a safer `rm` that goes to a recoverable trash.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `cp: omitting directory` | Missing `-r` flag | `cp -r src/ dst/` |
| `Permission denied` | Need elevated privileges | `sudo cp ...` |
| `rm: cannot remove: Directory not empty` | Need recursive | `rm -r dir/` |
| `mv: cannot move: Device or resource busy` | File is open | Close it, or use `lsof file` to find process |

---

## See Also

- `rsync` — better than `cp` for large copies, syncing, network transfers
- `trash-cli` — safer alternative to `rm`
- `find` — for batch operations across directory trees
