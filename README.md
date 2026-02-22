# Learn Claude Code

A personal knowledge base for mastering [Claude Code](https://claude.ai/code) — Anthropic's CLI tool for AI-assisted software development.

## What's Here

| Folder | Contents |
|--------|----------|
| `docs/` | Guides on Claude Code features, configuration, and concepts |
| `examples/` | Example configs, hooks, skills, and MCP server setups |
| `workflows/` | Step-by-step patterns for common development tasks |

## Quick Reference

### Core Concepts
- **CLAUDE.md** — Project-level instructions that Claude reads automatically ([docs](docs/claude-md.md))
- **Skills** — Reusable slash commands that extend Claude's capabilities ([docs](docs/skills.md))
- **MCP Servers** — External tool integrations (GitHub, Notion, browser, etc.) ([docs](docs/mcp-servers.md))
- **Hooks** — Shell commands that run in response to Claude Code events ([docs](docs/hooks.md))
- **Subagents** — Parallel task execution via the Task tool ([docs](docs/subagents.md))

### Key Commands
| Command | What it does |
|---------|-------------|
| `claude` | Start an interactive session |
| `claude "prompt"` | Run a one-shot command |
| `claude -p "prompt"` | Print mode (no interactive UI) |
| `/help` | Show available commands in a session |
| `/init` | Generate a CLAUDE.md for current project |
| `/compact` | Compress conversation context |
| `/cost` | Show token usage and cost |
| `/memory` | Edit auto-memory (MEMORY.md) |

### Configuration Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.claude/CLAUDE.md` | Global | Personal instructions for all projects |
| `<project>/CLAUDE.md` | Project | Project-specific instructions |
| `~/.claude/settings.json` | Global | Permissions, MCP servers, hooks |
| `<project>/.claude/settings.json` | Project | Project-level settings |
| `~/.claude/keybindings.json` | Global | Custom keyboard shortcuts |

## Status

This is a living document — I'm actively learning Claude Code and updating this as I go.
