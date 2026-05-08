# The Compendium

> 📚 Personal CLI compendium — focused, opinionated reference notes for command-line tools I actually use. Markdown-based, organized by tool, built for fast lookup.

This is my personal collection of cheatsheets for command-line tools. The goal is fast lookup: when I need to remember _that one flag_, I want to find it in seconds without leaving the editor or scrolling through `man` pages.

Every file follows the same structure (see [`TEMPLATE.md`](./TEMPLATE.md)) so I always know where to look.

---

## Why

- `man` pages are exhaustive but exhausting.
- Online docs are slow and require a browser.
- I forget the same 3 flags every time.
- Writing things down is the best way to remember them.
- Future me deserves nice things.

---

## Index

### Basics
- [Paths & Navigation](./basics/paths.md) — `cd`, `pwd`, `tree`, path shortcuts

### Filesystem
- [`ls`](./filesystem/ls.md) — list directory contents
- [File Operations](./filesystem/file-operations.md) — `touch`, `mkdir`, `cp`, `mv`, `rm`, `shred`
- [Viewing Files](./filesystem/viewing-files.md) — `cat`, `less`, `head`, `tail`, `watch`
- [Finding Files](./filesystem/finding-files.md) — `find`, `locate`, `which`, `whereis`
- [Timestamps & Date](./filesystem/timestamps-and-date.md) — `stat`, `touch -t`, `date`, `cal`

### Shell
- [Piping & Redirection](./shell/piping-redirection.md) — `|`, `>`, `>>`, `2>&1`, `tee`
- [Bash History](./shell/bash-history.md) — `history`, `!!`, `Ctrl+R`, `HISTCONTROL`
- [Keyboard Shortcuts](./shell/keyboard-shortcuts.md) — readline shortcuts, terminal control
- [Getting Help](./shell/getting-help.md) — `man`, `--help`, `apropos`, `tldr`

### Media
- [Yt-dlp](./media/yt-dlp.md) — download videos and audio from Youtube and other sites

### System
- [`sudo` & `su`](./system/sudo-su.md) — running commands as root or other users

### Network
- [`ssh`](./network/ssh.md) — secure shell, named keys, config aliases
- [`scp`](./network/scp.md) — secure copy over SSH

---

## Structure

Every cheatsheet follows this template:

```
# Tool Name
> One-line description

## Quick Reference     # 5-10 commands you use 90% of the time
## Core Concepts       # mental model (for complex tools)
## Syntax              # canonical command form
## Common Flags        # individual flags with one-line explanations
## Real-World Use Cases # full commands grouped by goal
## Combining with Other Tools  # pipes, common combos
## Configuration       # config file location and useful settings
## Gotchas & Notes     # things that bit me
## Troubleshooting     # symptom → cause → fix
## See Also            # related tools, alternatives, links
```

Sections are removed when not relevant — a simple tool like `ls` doesn't need "Configuration".

---

## How I Use This

- **Edit:** Obsidian (with this folder as a vault) and VS Code.
- **Search:** `grep -r "pattern" .` from inside the repo, or Obsidian's built-in search.
- **Sync:** committed to git, cloned on every machine I use.
- **Add:** when I learn a new tool worth keeping, I copy `TEMPLATE.md` and start from there.

---

## Contributing (to my future self)

1. Copy `TEMPLATE.md` to the right folder.
2. Fill in what you know now. Don't try to be exhaustive — add as you learn.
3. When a flag bites you, add it to **Gotchas**.
4. When you find a great use case, add it to **Real-World Use Cases**.
5. Keep examples runnable. No placeholders without context.

---

## Tools I Want to Add

A running list — pull request to self.

- [ ] `git` (advanced)
- [ ] `ffmpeg`
- [ ] `rsync`
- [ ] `tar` & `gzip`
- [ ] `awk`
- [ ] `sed`
- [ ] `jq`
- [ ] `curl`
- [ ] `tmux`
- [ ] `grep` & `ripgrep`
- [ ] `docker`
- [ ] `systemctl`

---

## License

[MIT](./LICENSE) — use whatever's useful, no warranty.
