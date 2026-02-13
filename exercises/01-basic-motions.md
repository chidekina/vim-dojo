# Exercise 01: Basic Motions

## Goal
Navigate without arrow keys or mouse. Your hands never leave home row.

## The Basics

| Key | Motion |
|-----|--------|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |

## Word Motions (MORE USEFUL!)

| Key | Motion |
|-----|--------|
| `w` | Next word start |
| `W` | Next WORD start (ignores punctuation) |
| `b` | Previous word start |
| `B` | Previous WORD start |
| `e` | End of word |
| `E` | End of WORD |

## Line Motions

| Key | Motion |
|-----|--------|
| `0` | Start of line |
| `^` | First non-blank character |
| `$` | End of line |
| `f{char}` | Find char forward (on it) |
| `F{char}` | Find char backward |
| `t{char}` | Till char forward (before it) |
| `T{char}` | Till char backward |
| `;` | Repeat last f/F/t/T |
| `,` | Repeat last f/F/t/T (reverse) |

---

## Practice

Open `../practice-files/motions.txt` and try:

1. **Move by words**: Go to each word using only `w` and `b`
2. **Jump to chars**: Use `f` to jump to specific characters
3. **Line navigation**: Use `0`, `^`, `$` to move within lines
4. **NO ARROW KEYS!** If you use them, start over

## Challenge

Navigate from START to END using the minimum keystrokes:

```
START here and navigate to the END of this line END
```

Optimal: `f E` then `f E` then `f E` (6 keystrokes) or `3f E` (4 keystrokes)

## Mastery Checklist

- [ ] I can navigate without arrow keys
- [ ] I use `w/b` more than `h/l`
- [ ] I use `f/t` to jump within lines
- [ ] I know the difference between `w` and `W`
