# Exercise 02: Text Objects

## Goal
Edit entire "objects" (words, quotes, brackets) with single commands.

## The Pattern

```
{operator}{modifier}{object}
```

**Operators:**
| Key | Action |
|-----|--------|
| `d` | Delete |
| `c` | Change (delete + insert) |
| `y` | Yank (copy) |
| `v` | Visual select |

**Modifiers:**
| Key | Meaning |
|-----|---------|
| `i` | Inside (inner) |
| `a` | Around (includes delimiters) |

**Objects:**
| Key | Object |
|-----|--------|
| `w` | Word |
| `W` | WORD |
| `s` | Sentence |
| `p` | Paragraph |
| `"` | Double quotes |
| `'` | Single quotes |
| `` ` `` | Backticks |
| `(` or `)` | Parentheses |
| `{` or `}` | Curly braces |
| `[` or `]` | Square brackets |
| `<` or `>` | Angle brackets |
| `t` | HTML/XML tag |

---

## Essential Combos

| Command | Action |
|---------|--------|
| `ciw` | Change inner word |
| `ci"` | Change inside quotes |
| `ca"` | Change around quotes (includes quotes) |
| `di(` | Delete inside parentheses |
| `da{` | Delete around braces |
| `yiw` | Yank inner word |
| `vip` | Visual select paragraph |
| `cit` | Change inside HTML tag |

---

## Practice

Open `../practice-files/text-objects.txt` and:

1. Change the word `REPLACE` to `fixed` using `ciw`
2. Delete content inside quotes without deleting quotes
3. Change function arguments inside parentheses
4. Delete entire HTML tag contents

## Mental Model

Think: **"Change Inside Word"** = `ciw`
Think: **"Delete Around Quotes"** = `da"`
Think: **"Yank Inside Parentheses"** = `yi(`

## Mastery Checklist

- [ ] I use `ciw` instead of selecting + deleting
- [ ] I can change content inside any bracket type
- [ ] I understand `i` (inside) vs `a` (around)
- [ ] I can work with nested structures
