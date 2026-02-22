# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **knowledge base and reference repository** for learning and mastering Claude Code (Anthropic's CLI tool for AI-assisted development). It contains documentation, tips, workflows, and examples — not application code.

## Content Structure

- `docs/` — Organized guides and reference material on Claude Code features
- `examples/` — Example configurations, hooks, skills, and MCP setups
- `workflows/` — Step-by-step workflow guides for common development patterns
- `CLAUDE.md` — This file; also serves as a living example of how CLAUDE.md works

## Working in This Repository

### This is a documentation repo
- There is no build system, test suite, or linting. Content is Markdown files.
- Changes should be reviewed for accuracy before committing — Claude Code evolves quickly and details can become outdated.
- Prefer updating existing files over creating new ones when topics overlap.

### Writing conventions
- Use clear, concise language appropriate for developers who are new to Claude Code
- Include practical examples and commands, not just descriptions
- Structure docs with scannable headers and bullet points
- Mark version-specific information with the Claude Code version or date it was verified
- Link between related docs rather than duplicating content

### Git workflow
- `main` branch is the primary branch
- Use descriptive commit messages that summarize what knowledge was added or updated
- No CI/CD — this is a static knowledge base
