# Exercise 03: Operators + Motions

## Goal
Combine operators with motions for powerful editing.

## The Formula

```
{operator}{motion}
```

Any operator works with any motion. This is vim's superpower.

## Core Operators

| Operator | Action |
|----------|--------|
| `d` | Delete |
| `c` | Change (delete + insert mode) |
| `y` | Yank (copy) |
| `>` | Indent right |
| `<` | Indent left |
| `=` | Auto-indent |
| `gU` | Uppercase |
| `gu` | Lowercase |

## Double = Line

Double any operator to apply to current line:
- `dd` - Delete line
- `cc` - Change line
- `yy` - Yank line
- `>>` - Indent line
- `==` - Auto-indent line

## Power Combos

| Command | Action |
|---------|--------|
| `d$` | Delete to end of line |
| `d0` | Delete to start of line |
| `dG` | Delete to end of file |
| `dgg` | Delete to start of file |
| `cw` | Change word |
| `c$` | Change to end of line (same as `C`) |
| `yf)` | Yank up to and including `)` |
| `dt"` | Delete till quote |
| `gUw` | Uppercase word |
| `gUiw` | Uppercase inner word |
| `>ip` | Indent paragraph |
| `=G` | Auto-indent to end of file |

## Counts

Add a number before operator or motion:
- `3dd` - Delete 3 lines
- `d3w` - Delete 3 words
- `5j` - Move down 5 lines
- `2yy` - Yank 2 lines

---

## Practice

Open `../practice-files/operators.txt` and:

1. Delete from cursor to end of line
2. Change the next 3 words
3. Uppercase an entire function name
4. Indent a block of code

## Mental Model

Think in sentences:
- "Delete to End" = `d$`
- "Change 3 Words" = `c3w`
- "Yank Inside Braces" = `yi{`
- "Uppercase Word" = `gUiw`

## Mastery Checklist

- [ ] I think in {operator}{motion} patterns
- [ ] I use counts to repeat motions
- [ ] I know `D`, `C`, `Y` shortcuts
- [ ] I can indent/format blocks
