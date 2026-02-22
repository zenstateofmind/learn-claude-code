# Hooks — Event-Driven Shell Commands

Hooks are shell commands that run automatically in response to Claude Code events. They let you enforce rules, run formatters, or add custom behavior.

## Hook Events

| Event | When it fires |
|-------|--------------|
| `PreToolUse` | Before a tool is executed |
| `PostToolUse` | After a tool completes |
| `SessionStart` | When a conversation begins |
| `Notification` | When Claude sends a notification |

## Configuration

Hooks are defined in `settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "prettier --write $CLAUDE_FILE_PATH"
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "echo 'Bash command about to run: $CLAUDE_BASH_COMMAND'"
      }
    ]
  }
}
```

## Use Cases

- **Auto-format** code after every file write/edit
- **Lint checks** before committing
- **Block dangerous commands** (prevent `rm -rf /`, force push to main, etc.)
- **Custom logging** of Claude's actions
- **Load context** at session start (inject project state, recent changes, etc.)

## Tips

- Hook output is shown to Claude as feedback — it can react to hook results
- Hooks that exit with non-zero status block the action
- Use `$CLAUDE_FILE_PATH`, `$CLAUDE_BASH_COMMAND` etc. for context variables
- Keep hooks fast — they run synchronously and block Claude's workflow
