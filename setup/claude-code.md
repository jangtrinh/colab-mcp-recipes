# Setup: Claude Code

> Connect Anthropic's Claude Code CLI to Colab MCP for AI-powered notebook automation.

## Prerequisites

- **Claude Code** installed ([docs](https://docs.anthropic.com/en/docs/claude-code))
- **Google Account** with Colab access
- **Python 3.10+** with `uv` installed

## Step 1: Install the MCP Transport

```bash
pip install uv
```

## Step 2: Configure MCP

Claude Code reads MCP config from your project's `.mcp.json` or global settings.

### Option A: Project-level (recommended)

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "colab-mcp": {
      "command": "uvx",
      "args": ["git+https://github.com/googlecolab/colab-mcp"],
      "timeout": 30000
    }
  }
}
```

### Option B: Global

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "colab-mcp": {
      "command": "uvx",
      "args": ["git+https://github.com/googlecolab/colab-mcp"],
      "timeout": 30000
    }
  }
}
```

## Step 3: Verify Connection

Launch Claude Code and test:

```
> Use Colab MCP to create a notebook that calculates and prints the first 20 Fibonacci numbers.
```

You should see Claude create a notebook, add a code cell, execute it, and return the results.

## Troubleshooting

| Problem | Solution |
|---------|---------|
| "MCP server not found" | Check that `uvx` is in your PATH: `which uvx` |
| Connection refused | Restart Claude Code after modifying `.mcp.json` |
| Slow first run | `uvx` downloads the package on first call — subsequent runs are cached |
| Auth popup blocked | Allow popups for `accounts.google.com` in your browser |

## Tips

- **Combine with other MCP servers**: Claude Code supports multiple MCP servers — add GitHub MCP, filesystem, etc. alongside Colab MCP
- **Extended thinking**: For complex ML recipes, enable extended thinking for better planning
- **Session persistence**: Claude Code maintains MCP connections across the entire session

---

← [Back to README](../README.md)
