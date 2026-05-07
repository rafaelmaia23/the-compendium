# Paths & Navigation

> Moving around the filesystem. The mental model behind every other command.

---

## Quick Reference

```bash
pwd                 # print current directory
cd                  # go to home
cd ~                # go to home
cd -                # go to previous directory
cd ..               # go up one level
cd /path/to/dir     # go to absolute path
```

---

## Core Concepts

- **Absolute paths** start with `/` — anchored to root, work from anywhere
- **Relative paths** don't start with `/` — relative to current directory (`pwd`)
- **`.`** is the current directory
- **`..`** is the parent directory
- **`~`** is your home directory (`/home/username`)
- **`~user`** is another user's home directory

---

## Path Shortcuts

```bash
.                   # current working directory
..                  # parent directory
~                   # current user's home (~ = $HOME)
~/Documents         # path relative to home
~user               # another user's home
-                   # previous directory (only with cd)
/                   # filesystem root
```

---

## Common Commands

```bash
# print working directory
pwd

# change directory
cd /etc
cd ~/Documents
cd ../..            # up two levels
cd -                # toggle between two directories

# show absolute path of a file
realpath file.txt
readlink -f file.txt
```

---

## Tree (visualizing directory structure)

```bash
# install
sudo apt install tree

# basic tree of current directory
tree

# tree of specific directory
tree ~/Documents

# directories only
tree -d .

# show absolute paths
tree -f .

# limit depth
tree -L 2

# include hidden files
tree -a

# show file sizes
tree -h

# ignore patterns
tree -I 'node_modules|.git'
```

---

## Real-World Use Cases

### Toggle between two directories quickly

```bash
cd ~/projects/app
cd /var/log
cd -                # back to ~/projects/app
cd -                # back to /var/log
```

### Get the absolute path of a file in a script

```bash
realpath myfile.txt
# => /home/user/projects/myfile.txt
```

### Show project structure ignoring noise

```bash
tree -L 3 -I 'node_modules|.git|__pycache__|venv'
```

### Navigate using pushd/popd (directory stack)

```bash
pushd /etc          # go to /etc, save current dir on stack
pushd /var/log      # go to /var/log, save /etc on stack
dirs                # show stack
popd                # back to /etc
popd                # back to original
```

---

## Gotchas & Notes

- **`cd` with no args goes to `$HOME`** — not to `/` like some people expect.
- **`cd -` prints the directory it's switching to** — useful in scripts.
- **`~` is expanded by the shell, not the command** — quoting it (`"~"`) prevents expansion.
- **Tab completion respects the path prefix** — `cd /et<TAB>` completes to `/etc/`.

---

## See Also

- `ls` — list contents of paths
- `find` — search within paths
- `which` / `type` — find where commands live in `$PATH`
