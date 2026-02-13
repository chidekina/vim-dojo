# Exercise 05: Search & Replace

## Goal
Find and modify text efficiently across files.

## Basic Search

| Key | Action |
|-----|--------|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search word under cursor (forward) |
| `#` | Search word under cursor (backward) |

## Search Tips

- `/\cword` - Case insensitive search
- `/\Cword` - Case sensitive search
- `/word\c` - Also works at end
- `/\<word\>` - Exact word match

## Substitute (Replace)

```vim
:s/old/new/       " Replace first in line
:s/old/new/g      " Replace all in line
:%s/old/new/g     " Replace all in file
:%s/old/new/gc    " Replace all, confirm each
```

## Substitute Flags

| Flag | Meaning |
|------|---------|
| `g` | Global (all in line) |
| `c` | Confirm each |
| `i` | Case insensitive |
| `I` | Case sensitive |
| `n` | Count matches, don't replace |

## Ranges

```vim
:5,10s/old/new/g     " Lines 5-10
:.,$s/old/new/g      " Current line to end
:'<,'>s/old/new/g    " Visual selection
```

## Advanced Patterns

```vim
:%s/\s\+$//g         " Remove trailing whitespace
:%s/foo/bar/gi       " Case insensitive replace
:%s/\(foo\)/[\1]/g   " Wrap foo in brackets (capture group)
:%s/"/'/g            " Replace all " with '
```

---

## Quick Replace Tricks

| Command | Action |
|---------|--------|
| `cgn` | Change next search match |
| `.` | Repeat the change |
| `gn` | Select next search match |

**Workflow:**
1. `/word` - Search for word
2. `cgn` - Change it
3. Type replacement
4. `Esc`
5. `.` - Repeat for next match

This is often faster than `:%s/`!

---

## Practice

Open `../practice-files/search.txt` and:

1. Search for "TODO" and navigate matches
2. Replace all "error" with "warning"
3. Use `cgn` + `.` to change selective matches
4. Remove all trailing whitespace

## Mastery Checklist

- [ ] I use `*` to search word under cursor
- [ ] I know basic substitute syntax
- [ ] I use `cgn` for selective replacements
- [ ] I can do regex-based replacements
