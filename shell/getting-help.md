# Getting Help in Linux

> When you don't remember a command's flags, syntax, or what it even does. The terminal has thorough docs built in — most people just don't use them.

---

## Quick Reference

```bash
man command             # full manual page
command --help          # short usage info
help command            # for shell builtins (cd, alias, etc.)
type command            # is it a builtin, alias, function, or file?
apropos keyword         # search man pages by keyword
tldr command            # community-curated examples (install separately)
```

---

## man — manual pages

```bash
# show manual for command
man ls

# show specific section (when same name exists in multiple sections)
man 1 printf            # printf the command
man 3 printf            # printf the C function

# search inside man page (uses less)
# /pattern    — search forward
# ?pattern    — search backward
# n / N       — next/previous match
# h           — help
# q           — quit

# search all man pages by keyword
man -k uname
man -k "copy files"
apropos passwd          # same as man -k

# show only one-line description
whatis ls

# show all matching man pages (if multiple sections)
man -a printf

# show the path to the man page file
man -w ls
```

### Manual sections

| Section | Contents |
|---|---|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions (C) |
| 4 | Special files (devices) |
| 5 | File formats and config files |
| 6 | Games |
| 7 | Miscellaneous (conventions, protocols) |
| 8 | Sysadmin commands |

---

## --help / -h

```bash
# usually shows brief usage
ls --help
rm --help

# some commands use -h
some_command -h

# some need -? or no flag at all
git
docker
```

---

## help — shell builtins

```bash
# for commands built into bash (cd, alias, export, etc.)
help cd
help alias
help export

# list all builtins
help

# why this matters: man cd doesn't show much, help cd shows real info
```

---

## type / which / whereis

```bash
# what kind of command is this?
type ls                 # ls is /usr/bin/ls
type cd                 # cd is a shell builtin
type ll                 # ll is aliased to `ls -alF`

# show all matches
type -a python

# just the executable path (in $PATH)
which python

# show executable + man page + source
whereis python

# command — show what would actually run
command -v python
```

---

## apropos / whatis

```bash
# find commands by keyword (searches man page descriptions)
apropos network
apropos "remove files"

# same thing
man -k network

# one-line description of a command
whatis ls
whatis grep awk sed     # multiple at once
```

---

## info — GNU manuals (more detailed than man)

```bash
# many GNU tools have richer docs in info
info coreutils

# specific topic
info coreutils 'ls invocation'

# navigation:
# n / p     next/previous node
# u         up to parent
# Enter     follow link
# q         quit
```

---

## tldr — practical examples

```bash
# install
sudo apt install tldr
# or
npm install -g tldr

# usage — shows common examples instead of full reference
tldr tar
tldr ffmpeg
tldr git rebase

# update local cache
tldr -u
```

---

## Real-World Use Cases

### "What does this flag do?"

```bash
man ls
# /^\s*-l        # search for the flag definition (common pattern)
```

### "I forgot the command name but it does X"

```bash
apropos "compress files"
apropos "monitor disk"
```

### "Is this a real command or just an alias?"

```bash
type ll
# ll is aliased to `ls -alF'
```

### "Where does this command live?"

```bash
which python
whereis python
```

### "Show me typical examples, not the whole manual"

```bash
tldr rsync
```

### "Find all commands related to networking"

```bash
apropos network | less
```

### "Read the manual outside the terminal"

```bash
man -t ls | ps2pdf - ls.pdf      # convert to PDF
man ls | col -b > ls.txt         # plain text
```

### Get help inside an interactive program

```bash
# vim
:help

# less / man
h

# python repl
help()
help(str)

# most programs
?
```

---

## Gotchas & Notes

- **Some commands have no man page** — try `--help`, `info`, or `tldr` instead.
- **Shell builtins (cd, alias, etc.) don't have great man pages** — `man cd` shows the bash-builtins page, but `help cd` shows what you actually want.
- **Man pages can be long** — use `/pattern` to search, `g`/`G` to jump to start/end.
- **`--help` output goes to stdout** for most commands but to stderr for some — pipe with `2>&1 | less` to be safe.
- **`info` has a steeper learning curve than `man`** but more thorough docs for GNU tools.
- **`tldr` is community-maintained** — quality varies, but the most common commands are excellent.

---

## See Also

- `Keyboard Shortcuts` cheatsheet — for navigating man/less
- `cheat` — another cheatsheet tool, similar to tldr
- `bro` / `eg` — alternative example-based help tools
