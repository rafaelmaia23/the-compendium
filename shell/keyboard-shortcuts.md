# Keyboard Shortcuts

> Bash/readline shortcuts that make terminal work fast. Most of these also work in any program using readline (psql, python REPL, etc.).

---

## Quick Reference

```
Ctrl+L          clear screen
Ctrl+C          cancel current command
Ctrl+D          exit shell (or end of input)
Ctrl+Z          suspend running program
Ctrl+R          reverse search history
Ctrl+A / Ctrl+E start / end of line
Tab             autocomplete
Tab Tab         show all completions
```

---

## Command Editing (cursor movement)

| Shortcut | Action |
|---|---|
| `Ctrl+A` | move to start of line |
| `Ctrl+E` | move to end of line |
| `Alt+B` | move back one word |
| `Alt+F` | move forward one word |
| `Ctrl+B` | move back one character (= left arrow) |
| `Ctrl+F` | move forward one character (= right arrow) |
| `Ctrl+XX` | toggle between current position and start |

---

## Command Editing (text manipulation)

| Shortcut | Action |
|---|---|
| `Ctrl+U` | cut from cursor to start of line |
| `Ctrl+K` | cut from cursor to end of line |
| `Ctrl+W` | cut word before cursor |
| `Alt+D` | cut word after cursor |
| `Ctrl+Y` | paste (yank) what was cut |
| `Ctrl+T` | swap two characters |
| `Alt+T` | swap two words |
| `Alt+U` | uppercase word |
| `Alt+L` | lowercase word |
| `Alt+C` | capitalize word |
| `Ctrl+_` | undo last edit |

---

## History Navigation

| Shortcut | Action |
|---|---|
| `Up` / `Ctrl+P` | previous command |
| `Down` / `Ctrl+N` | next command |
| `Ctrl+R` | reverse search |
| `Ctrl+G` | cancel reverse search |
| `Alt+.` | insert last argument of previous command |
| `Esc .` | same as Alt+. |

---

## Process Control

| Shortcut | Action |
|---|---|
| `Ctrl+C` | send SIGINT (interrupt — usually kills process) |
| `Ctrl+Z` | send SIGTSTP (suspend — pauses process) |
| `Ctrl+D` | send EOF (end of input — exits shell if line is empty) |
| `Ctrl+\` | send SIGQUIT (quit with core dump) |
| `Ctrl+S` | pause terminal output |
| `Ctrl+Q` | resume terminal output |

---

## Screen Control

| Shortcut | Action |
|---|---|
| `Ctrl+L` | clear screen (same as `clear`) |
| `Ctrl+S` | freeze terminal (yes, really — press Ctrl+Q to unfreeze) |
| `Ctrl+Q` | unfreeze terminal |

---

## Tab Completion

| Shortcut | Action |
|---|---|
| `Tab` | complete (if unique) |
| `Tab Tab` | show all possible completions |
| `Alt+?` | list possible completions |
| `Alt+*` | insert all possible completions |

---

## Terminal Application Shortcuts (gnome-terminal etc.)

These depend on your terminal app, but most follow these defaults:

| Shortcut | Action |
|---|---|
| `Ctrl+Alt+T` | open new terminal window |
| `Ctrl+Shift+T` | new tab |
| `Ctrl+Shift+W` | close tab |
| `Ctrl+Shift+N` | new window |
| `Ctrl+Shift+C` | copy |
| `Ctrl+Shift+V` | paste |
| `Ctrl+PageUp/Dn` | switch tabs |
| `F11` | fullscreen |

---

## Real-World Use Cases

### You typed a long command but want to run something else first

```
Ctrl+U         # cut the entire line (saves it)
# run your other command
Ctrl+Y         # paste it back
```

### Fix a typo at the start of a long command

```
Ctrl+A         # jump to start
# edit
Ctrl+E         # jump to end
Enter
```

### Frozen terminal (looks like nothing's happening)

```
Ctrl+Q         # you probably hit Ctrl+S by accident
```

### Running command is taking too long

```
Ctrl+C         # kill it
# or, to keep it but get your prompt back:
Ctrl+Z         # suspend
bg             # send to background
```

### Reuse the last argument from previous command

```bash
mkdir /a/very/long/path
cd <Alt+.>     # inserts /a/very/long/path
```

---

## Gotchas & Notes

- **`Ctrl+S` freezes your terminal.** If your terminal seems dead, press `Ctrl+Q`. Disable with `stty -ixon`.
- **`Ctrl+D` exits the shell** if the line is empty. Otherwise it deletes the character under the cursor.
- **`Ctrl+C` doesn't always kill** — programs can trap it. Use `Ctrl+\` (SIGQUIT) for stubborn ones, or `kill -9` from another terminal.
- **`Ctrl+Z` doesn't kill — it suspends.** The process is still there. Use `fg` to resume, `bg` to keep running in background, or `kill %1` to terminate.
- **Alt key may not work on macOS Terminal** — enable "Use Option as Meta key" in Terminal preferences.
- **Vi mode** — if you prefer vim-style editing: `set -o vi` in `~/.bashrc`. Default is emacs mode (`set -o emacs`).
- **Most readline shortcuts work in other tools** — `psql`, `python`, `irb`, anything using readline/libedit.

---

## See Also

- `Bash History` cheatsheet — for `Ctrl+R` and `!` history expansion details
- `stty -a` — see and configure terminal settings
- `man readline` — full reference for line editing shortcuts
