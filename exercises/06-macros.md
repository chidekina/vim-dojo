# Exercise 06: Macros

## Goal
Record and replay sequences of commands to automate repetitive edits.

## Recording Macros

| Key | Action |
|-----|--------|
| `q{register}` | Start recording to register (a-z) |
| `q` | Stop recording |
| `@{register}` | Play macro |
| `@@` | Replay last macro |
| `{count}@{register}` | Play macro N times |

## Workflow

1. **Plan** - What do you want to do? Think through the steps.
2. **Position** - Start from a consistent position (start of line, etc.)
3. **Record** - `qa` to record into register `a`
4. **Execute** - Do the edit once, using repeatable motions
5. **Stop** - `q` to stop recording
6. **Replay** - `@a` to replay, `@@` to repeat

## Tips for Good Macros

- Start at beginning of line (`0`) or first character (`^`)
- End in position ready for next iteration (`j0`)
- Use motions that work on any line (`w`, `f`, `$`)
- Avoid specific counts (use motions instead)

## Example: Format List

Turn this:
```
item one
item two
item three
```

Into this:
```
- item one
- item two
- item three
```

**Macro:** `qa0i- <Esc>j0q`

Then: `2@a` or `@@` twice

---

## Editing Macros

Macros are stored in registers. To edit:

1. `"ap` - Paste register a
2. Edit the text
3. `"ayy` - Yank back to register a

Or use `:let @a = 'commands'`

## Running on Multiple Lines

Visual select lines, then:
```
:normal @a
```

This runs macro on each selected line.

---

## Practice

Open `../practice-files/macros.txt` and:

1. Record a macro to add quotes around each word
2. Record a macro to convert snake_case to camelCase
3. Apply a macro to 10 lines at once
4. Edit a macro by modifying the register

## Common Macro Patterns

| Task | Macro Pattern |
|------|---------------|
| Add prefix | `0i{prefix}<Esc>j` |
| Add suffix | `A{suffix}<Esc>j0` |
| Wrap in quotes | `0i"<Esc>A"<Esc>j` |
| Delete first word | `0dw j` |

## Mastery Checklist

- [ ] I can record and replay macros
- [ ] I design macros to end ready for next line
- [ ] I can run macros on visual selection
- [ ] I can edit macros via registers
