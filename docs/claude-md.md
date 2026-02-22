# CLAUDE.md — Project Instructions

CLAUDE.md is the most important configuration file in Claude Code. It's automatically loaded at the start of every conversation and tells Claude how to work in your project.

## How It Works

Claude Code looks for CLAUDE.md files in multiple locations, loaded in this order:

1. **`~/.claude/CLAUDE.md`** — Global instructions (your personal preferences, applied to all projects)
2. **`<project-root>/CLAUDE.md`** — Project instructions (shared with team via git)
3. **`<project-root>/.claude/CLAUDE.md`** — Local project instructions (gitignored, personal overrides)

All found files are concatenated and injected into the system prompt.

## What to Put In It

### High-value content
- **Build/test/lint commands** — especially single-test commands that save time
- **Architecture overview** — the "big picture" that requires reading multiple files to understand
- **Project conventions** — naming patterns, file organization, patterns the codebase follows
- **Non-obvious workflows** — things a new developer wouldn't discover by reading code alone

### What to skip
- Generic best practices (Claude already knows these)
- File-by-file descriptions (Claude can discover these with tools)
- Obvious instructions ("write clean code", "add error handling")

## Tips

- Use `/init` to auto-generate a starting CLAUDE.md for any project
- Keep it under ~200 lines for the project-level file — Claude reads the whole thing every conversation
- Update it as your project evolves; stale instructions cause confusion
- Use your global `~/.claude/CLAUDE.md` for personal preferences (editor style, communication tone, etc.)

## Example Structure

```markdown
# CLAUDE.md

## Build & Test
- `npm run dev` — start dev server on port 3000
- `npm test` — run full test suite
- `npm test -- --grep "test name"` — run a single test

## Architecture
Brief description of how the app is structured...

## Conventions
- Components in PascalCase, utilities in camelCase
- All API routes go through `src/api/` middleware chain
```
