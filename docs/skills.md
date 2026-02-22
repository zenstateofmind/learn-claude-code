# Skills — Reusable Slash Commands

Skills are reusable prompts that extend Claude Code with specialized workflows. They're invoked with `/skill-name` syntax.

## How Skills Work

A skill is a `SKILL.md` file that gets loaded into Claude's context when invoked. Skills can:
- Define step-by-step workflows (TDD, debugging, code review)
- Provide domain-specific knowledge (framework patterns, style guides)
- Automate multi-step processes (PR creation, deployment checklists)

## Built-in vs Custom Skills

### Built-in
Claude Code ships with several skills like `/init`, `/compact`, `/help`. These are always available.

### Custom (via plugins/settings)
Skills from plugins (like `compound-engineering`) add specialized workflows. View available skills with the `/` prefix in a session.

## Creating Your Own Skills

Skills live in a `skills/` directory and follow this structure:

```
skills/
  my-skill/
    SKILL.md    # The skill definition
```

A SKILL.md contains:
- **Frontmatter** — name, description, trigger conditions
- **Instructions** — what Claude should do when the skill is invoked

## Useful Skills to Know

| Skill | Purpose |
|-------|---------|
| `/commit` | Create well-formatted git commits |
| `/review-pr` | Comprehensive PR review |
| `/init` | Generate CLAUDE.md for a project |
| `/compact` | Compress conversation to save context |

## Tips

- Skills are loaded on-demand, not always in memory — they don't cost context until invoked
- You can chain skills: brainstorm first, then implement
- If a skill doesn't exist for your workflow, you can create one
