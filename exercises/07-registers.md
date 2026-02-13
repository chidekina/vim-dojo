# Exercise 07: Registers

## Goal
Master vim's clipboard system - multiple clipboards and special registers.

## What Are Registers?

Registers are like named clipboards. Every yank/delete goes into a register.

## Viewing Registers

- `:reg` - Show all registers
- `:reg a` - Show register a
- `"ap` - Paste from register a

## Using Registers

**Yank to register:** `"{register}y{motion}`
**Paste from register:** `"{register}p`

Examples:
- `"ayiw` - Yank word to register a
- `"ap` - Paste from register a
- `"Ayy` - Append line to register a (uppercase = append)

## Special Registers

| Register | Contains |
|----------|----------|
| `""` | Default (last yank/delete) |
| `"0` | Last yank |
| `"1`-`"9` | Delete history (most recent = 1) |
| `"+` | System clipboard |
| `"*` | Primary selection (Linux) |
| `"_` | Black hole (delete without saving) |
| `".` | Last inserted text |
| `"%` | Current filename |
| `":` | Last command |
| `"/` | Last search |

## System Clipboard

Your config has `clipboard = 'unnamedplus'`, so `y` and `p` use system clipboard.

But explicitly:
- `"+y` - Yank to system clipboard
- `"+p` - Paste from system clipboard

## Black Hole Register

Delete without affecting other registers:
- `"_dd` - Delete line, don't save to register
- `"_diw` - Delete word, don't save

Useful when you want to keep something in `""` for pasting.

---

## Practical Workflows

### Swap Two Words
1. `"adiw` - Delete first word to register a
2. Move to second word
3. `diw` - Delete second word (goes to "")
4. `"aP` - Paste first word
5. Move to first position
6. `P` - Paste second word

### Multiple Clipboards
1. `"ayy` - Yank line to a
2. `"byy` - Yank another line to b
3. Now you have 2 things to paste: `"ap` or `"bp`

---

## Practice

Open `../practice-files/registers.txt` and:

1. Yank three different lines to registers a, b, c
2. Paste them in different order
3. Use the black hole register to delete without overwriting
4. Check your registers with `:reg`

## Mastery Checklist

- [ ] I understand the default register
- [ ] I can yank to named registers (a-z)
- [ ] I use black hole register when needed
- [ ] I can access delete history (1-9)
