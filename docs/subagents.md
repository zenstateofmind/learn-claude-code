# Subagents — Parallel Task Execution

Subagents (via the Task tool) let Claude spin up independent workers for complex, multi-step tasks without polluting the main conversation context.

## When to Use Subagents

- **Parallel research** — Search multiple things at once instead of sequentially
- **Complex multi-step tasks** — Isolate work that requires many tool calls
- **Code review** — Run multiple specialized reviewers in parallel
- **Large codebase exploration** — Explore different areas simultaneously

## How They Work

Claude uses the `Task` tool to launch a subagent with:
- A **prompt** describing what to do
- A **subagent_type** selecting the specialist (Bash, Explore, Plan, etc.)
- Optional **isolation** via git worktrees for code changes

The subagent runs independently, then returns its result to the main conversation.

## Common Subagent Types

| Type | Best for |
|------|----------|
| `Explore` | Codebase search and understanding |
| `Bash` | Running commands, git operations |
| `Plan` | Designing implementation strategies |
| `general-purpose` | Multi-step research tasks |

## Tips

- Subagents don't see the main conversation (unless noted) — provide full context in the prompt
- Launch independent subagents in parallel for speed
- Use `run_in_background: true` when you have other work to do while waiting
- Subagent results aren't shown to the user automatically — Claude summarizes them
