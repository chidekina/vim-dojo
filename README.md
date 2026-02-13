# Vim Dojo

A structured practice environment to master Neovim motions and commands.

## Philosophy

> "Slow is smooth, smooth is fast."

Don't rush. Practice each motion until it's muscle memory before moving on.

## Structure

```
exercises/       # Structured lessons (do in order)
practice-files/  # Files to practice editing
challenges/      # Daily mini-challenges
progress.md      # Track your journey
```

## Daily Practice Routine (15-20 min)

1. **Warm-up** (5 min): Open `practice-files/warmup.txt`, practice basic motions
2. **Lesson** (10 min): Work through one exercise from `exercises/`
3. **Challenge** (5 min): Try one challenge from `challenges/`

## Progress Tracking

After each session, update `progress.md` with:
- Date
- What you practiced
- New commands learned
- Difficulty (1-5)

## Quick Reference

| Mode | Key | Action |
|------|-----|--------|
| Normal | `i` | Insert before cursor |
| Normal | `a` | Insert after cursor |
| Normal | `o` | New line below |
| Normal | `O` | New line above |
| Insert | `jk` | Exit to normal (your config) |
| Normal | `<Space>` | Leader key |

## Resources

- `:Tutor` - Built-in Neovim tutorial
- [Vim Adventures](https://vim-adventures.com/) - Game
- [ThePrimeagen's Vim playlist](https://www.youtube.com/playlist?list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R)

Start with `exercises/01-basic-motions.md`
