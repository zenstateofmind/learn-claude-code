# MCP Servers — External Tool Integrations

MCP (Model Context Protocol) servers give Claude Code access to external tools and services — browsers, databases, APIs, design tools, and more.

## How MCP Works

MCP servers run as separate processes that expose tools to Claude. When configured, their tools appear alongside Claude's built-in tools.

## Configuration

MCP servers are configured in `settings.json`:

```json
// ~/.claude/settings.json (global)
// <project>/.claude/settings.json (project-level)
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@some/mcp-server"],
      "env": {
        "API_KEY": "..."
      }
    }
  }
}
```

## Common MCP Servers

| Server | What it provides |
|--------|-----------------|
| **Figma** | Read designs, extract design tokens, generate code from designs |
| **Notion** | Search, read, create pages and databases |
| **Browser (Chrome)** | Automate web pages, fill forms, take screenshots |
| **GitHub** | Already built-in via `gh` CLI, but MCP adds richer integration |
| **Context7** | Fetch up-to-date library documentation |

## Tips

- MCP tools appear as `mcp__servername__toolname` in Claude's tool list
- Some MCP tools are "deferred" — use `ToolSearch` to load them before calling
- MCP servers can be scoped globally or per-project
- Check available MCP servers at [modelcontextprotocol.io](https://modelcontextprotocol.io)
