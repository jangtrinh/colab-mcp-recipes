# Setup: Cursor / VS Code

> Connect Cursor or VS Code to Colab MCP for AI-powered notebook automation.

## Prerequisites

- **Cursor** ([cursor.com](https://cursor.com)) or **VS Code** ([code.visualstudio.com](https://code.visualstudio.com))
- **Google Colab extension** installed from the marketplace
- **Google Account** with Colab access
- **Python 3.10+** with `uv`

## Step 1: Install the MCP Transport

```bash
pip install uv
```

## Step 2: Install the Colab Extension

1. Open Cursor/VS Code
2. Go to Extensions (`Cmd+Shift+X` / `Ctrl+Shift+X`)
3. Search for **"Google Colab"**
4. Install the official extension by Google

## Step 3: Configure MCP

### For Cursor

Add to your project's `.cursor/mcp.json`:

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

### For VS Code (Copilot)

Add to your VS Code `settings.json` (`Cmd+Shift+P` → "Preferences: Open User Settings (JSON)"):

```json
{
  "mcp": {
    "servers": {
      "colab-mcp": {
        "command": "uvx",
        "args": ["git+https://github.com/googlecolab/colab-mcp"],
        "timeout": 30000
      }
    }
  }
}
```

## Step 4: Verify Connection

Open the AI chat panel and test:

```
Use Colab MCP to create a notebook that generates a matplotlib chart of sin(x) vs cos(x).
```

## Bonus: Dual Power Setup

You can use **both** the Colab extension (for direct notebook editing) and Colab MCP (for agent-driven automation) simultaneously:

```mermaid
graph TB
    A[Cursor / VS Code] --> B[Colab Extension]
    A --> C[AI Agent + MCP]
    B --> D[Interactive Editing]
    C --> D
    D --> E[Google Colab Runtime]
```

- **Colab Extension**: Interactive editing with cloud compute
- **Colab MCP**: AI agent creates and runs notebooks programmatically

## Troubleshooting

| Problem | Solution |
|---------|---------|
| MCP not recognized | Restart the editor after adding config |
| Extension conflicts | Disable other Jupyter extensions temporarily |
| `uvx` not found | Add `~/.local/bin` to your shell PATH |
| Cursor Agent mode | Ensure you're in Agent mode (not Ask mode) for MCP tools |

## Tips

- **Cursor Composer**: Use Composer mode for multi-step recipes — it handles tool calls better
- **VS Code Notebooks**: Create `.ipynb` directly, then connect to Colab runtime for GPU
- **Workspace config**: Put `.cursor/mcp.json` in the project root so the whole team gets the config

---

← [Back to README](../README.md)
