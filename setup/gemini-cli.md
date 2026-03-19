# Setup: Gemini CLI

> Connect Google's Gemini CLI to Colab MCP for AI-powered notebook automation.

## Prerequisites

- **Node.js** 18+ installed ([download](https://nodejs.org))
- **Google Account** with Colab access
- **Gemini CLI** installed:

```bash
npm install -g @anthropic-ai/gemini-cli
```

## Step 1: Install the MCP Transport

```bash
pip install uv
```

## Step 2: Configure MCP

Edit your Gemini CLI config file. The location depends on your OS:

| OS | Config Path |
|---|---|
| macOS | `~/.gemini/settings.json` |
| Linux | `~/.gemini/settings.json` |
| Windows | `%APPDATA%\gemini\settings.json` |

Add the Colab MCP server:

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

Start Gemini CLI and ask it to test the connection:

```
> Create a new Colab notebook with a single cell that prints "Hello from MCP!"
```

If successful, you'll see the agent create a notebook and execute the cell.

## Troubleshooting

| Problem | Solution |
|---------|---------|
| `uvx: command not found` | Run `pip install uv` and ensure `~/.local/bin` is in your PATH |
| Timeout errors | Increase `timeout` to `60000` in config |
| Auth errors | Ensure you're logged into Google in your default browser |
| `pip install uv` fails | Try `pipx install uv` or install from [astral.sh](https://docs.astral.sh/uv/) |

## Tips

- **GPU access**: When prompting, specify "use a GPU runtime" to get T4/L4 acceleration
- **Persistent notebooks**: Ask the agent to "save the notebook to Google Drive" to keep results
- **Multiple notebooks**: The agent can manage several notebooks simultaneously

---

← [Back to README](../README.md)
