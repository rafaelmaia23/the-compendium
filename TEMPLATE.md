# Tool Name

> One-line description of what this tool does and when you reach for it.

**Docs:** [official docs](https://example.com) | **Install:** `sudo apt install tool` | **Version notes:** _(if behavior changed across versions)_

---

## Quick Reference

The 5-10 commands you'll actually use 90% of the time. Keep this section short — it's the "I just need to remember that one flag" zone.

```bash
# most common usage
tool [main_args]

# second most common
tool -x [args]

# the one you always forget
tool --that-flag value
```

---

## Core Concepts

Brief notes on how the tool thinks. Skip if the tool is simple (e.g. `cp`). Essential for tools like `git`, `ffmpeg`, `awk`, `tmux` where you can't use them well without understanding the model.

- Concept 1: short explanation
- Concept 2: short explanation

---

## Syntax

```
tool [OPTIONS] [ARGUMENTS]
```

- `OPTIONS` — flags that modify behavior
- `ARGUMENTS` — what the tool acts on

---

## Common Flags / Options

```bash
# -v => verbose output
tool -v file

# -r => recursive
tool -r directory/

# --dry-run => simulate without making changes
tool --dry-run [args]

# -o file => write output to file
tool -o output.txt input
```

Group related flags together. One-line comment above each.

---

## Real-World Use Cases

The "what am I actually trying to do" section. Organized by goal, not by flag.

### Use case 1: descriptive name of the task

```bash
# what this does and why you'd want it
tool --flag1 --flag2 value input.txt
```

### Use case 2: another common task

```bash
# explanation
tool -x -y -z input
```

### Use case 3: the tricky one you had to google three times

```bash
# leave a note here on WHY this works, not just what it does
tool --weird-flag --because-of-edge-case input
```

---

## Combining with Other Tools

Pipes, redirects, and common combos. Especially useful for tools you rarely use alone.

```bash
# piping into another tool
tool input | other_tool -x

# using with find
find . -name "*.ext" -exec tool {} \;

# using with xargs for parallelism
ls *.ext | xargs -P 4 -I {} tool {}
```

---

## Configuration

If the tool reads a config file (`~/.toolrc`, `~/.config/tool/config`, etc.), document the settings you actually use here.

```bash
# location
~/.config/tool/config

# example config
setting1 = value
setting2 = value
```

---

## Gotchas & Notes

Things that bit you. Future-you will thank present-you for writing these down.

- **Gotcha 1:** description of the surprising behavior and how to avoid it
- **Gotcha 2:** the flag that does NOT do what its name suggests
- **Note:** version X behaves differently from version Y in this regard

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Error message X | What's actually wrong | Command to fix it |
| Hangs forever | Common reason | Workaround |

---

## See Also

- Related tool 1 — when to use it instead
- Related tool 2 — complementary use
- Useful link or blog post that helped you understand this
