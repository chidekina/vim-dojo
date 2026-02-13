# Exercise 08: Marks & Jumps

## Goal
Navigate large files and across files efficiently.

## Marks

Set a mark at current position, jump back later.

| Command | Action |
|---------|--------|
| `m{a-z}` | Set local mark (current file) |
| `m{A-Z}` | Set global mark (across files) |
| `'{mark}` | Jump to mark (line start) |
| `` `{mark} `` | Jump to mark (exact position) |
| `:marks` | List all marks |
| `:delmarks a` | Delete mark a |
| `:delmarks!` | Delete all lowercase marks |

## Special Marks

| Mark | Position |
|------|----------|
| `` ` ` `` or `''` | Previous position (before jump) |
| `` `. `` | Last edit location |
| `` `" `` | Last position when file was closed |
| `` `[ `` | Start of last change/yank |
| `` `] `` | End of last change/yank |
| `` `< `` | Start of last visual selection |
| `` `> `` | End of last visual selection |

## Jump List

Vim tracks your jumps. Navigate with:

| Command | Action |
|---------|--------|
| `Ctrl-o` | Jump back (older) |
| `Ctrl-i` | Jump forward (newer) |
| `:jumps` | Show jump list |

Jumps are: searches, marks, `G`, `gg`, `{`, `}`, etc.

## Change List

Navigate through edit locations:

| Command | Action |
|---------|--------|
| `g;` | Go to previous edit location |
| `g,` | Go to next edit location |
| `:changes` | Show change list |

---

## Practical Workflows

### Mark Important Locations
Working on a file? Mark key spots:
- `mf` - Mark the function you're editing
- `mt` - Mark the test file location
- `'f` - Jump back to function
- `'t` - Jump to tests

### Quick Back and Forth
1. Edit something
2. Search or jump elsewhere
3. `Ctrl-o` - Go back
4. `Ctrl-i` - Go forward again

### Resume After Break
1. Open file
2. `` `" `` - Jump to where you left off

---

## Practice

Open `../practice-files/marks.txt` and:

1. Set marks at three different locations
2. Jump between them using `'` and `` ` ``
3. Use `Ctrl-o` and `Ctrl-i` to navigate jump history
4. Use `g;` to revisit your edit locations

## Mastery Checklist

- [ ] I set marks for important locations
- [ ] I use `Ctrl-o` / `Ctrl-i` constantly
- [ ] I know `` `. `` and `` `" ``
- [ ] I use global marks for cross-file navigation
