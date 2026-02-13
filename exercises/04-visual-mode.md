# Exercise 04: Visual Mode

## Goal
Select text visually when operator+motion isn't enough.

## Three Visual Modes

| Key | Mode | Selects |
|-----|------|---------|
| `v` | Character | Character by character |
| `V` | Line | Entire lines |
| `Ctrl-v` | Block | Rectangle/column |

## In Visual Mode

Once in visual mode, use any motion to expand selection:
- `w` - Extend by word
- `}` - Extend to paragraph end
- `iw` - Select inner word
- `i"` - Select inside quotes
- `ap` - Select around paragraph

## Operations on Selection

After selecting, apply any operator:
- `d` - Delete selection
- `c` - Change selection
- `y` - Yank selection
- `>` - Indent selection
- `<` - Unindent selection
- `=` - Auto-format selection
- `U` - Uppercase selection
- `u` - Lowercase selection
- `~` - Toggle case

## Block Visual Mode (Ctrl-v)

The most powerful visual mode for column editing:

1. `Ctrl-v` - Start block select
2. Move to select columns
3. `I` - Insert at start of each line
4. Type your text
5. `Esc` - Apply to all lines

Example: Add `// ` to comment multiple lines.

---

## Useful Visual Commands

| Command | Action |
|---------|--------|
| `vip` | Select paragraph |
| `vi{` | Select inside braces |
| `va"` | Select around quotes |
| `Vj` | Select 2 lines |
| `ggVG` | Select entire file |
| `gv` | Reselect last selection |
| `o` | Jump to other end of selection |

---

## Practice

Open `../practice-files/visual.txt` and:

1. Select a paragraph and indent it
2. Use block mode to add `#` to multiple lines
3. Select inside quotes and change the text
4. Use `gv` to reselect after an operation

## When to Use Visual Mode

- When you need to see what you're selecting
- Block/column edits
- Selecting irregular regions
- When text object doesn't fit your needs

**But prefer operator+motion** when possible - it's faster!

## Mastery Checklist

- [ ] I know when to use `v`, `V`, `Ctrl-v`
- [ ] I can do column edits with block mode
- [ ] I use `gv` to reselect
- [ ] I reach for operator+motion first
