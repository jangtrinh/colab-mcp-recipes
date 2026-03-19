<p align="center">
  <img src="https://colab.research.google.com/img/colab_favicon_256px.png" width="80" alt="Colab Logo" />
  <br />
  <strong>×</strong>
  <br />
  <img src="https://modelcontextprotocol.io/favicon.svg" width="60" alt="MCP Logo" />
</p>

<h1 align="center">Colab MCP Recipes</h1>

<p align="center">
  <strong>The definitive collection of AI agent workflows for Google Colab MCP.</strong>
  <br />
  Turn your AI agent into a cloud-powered data scientist, ML engineer, and researcher.
  <br />
  <em>Curated by <a href="https://linkedin.com/in/jangtrinh">Jang Trịnh</a></em>
</p>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_Start-3_Steps-blue?style=for-the-badge" alt="Quick Start" /></a>
  <a href="https://github.com/googlecolab/colab-mcp"><img src="https://img.shields.io/badge/Colab_MCP-Official-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Colab MCP" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" /></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome" /></a>
</p>

---

## 💡 What is this?

**Google released [Colab MCP](https://github.com/googlecolab/colab-mcp) on March 17, 2026** — an open-source MCP server that lets any AI agent programmatically control Google Colab notebooks.

This repository is a **curated collection of ready-to-use workflow recipes** that unlock the full potential of Colab MCP. Each recipe gives you:

- 🎯 **Copy-paste prompt templates** that actually work
- 📋 **Step-by-step breakdowns** of what the agent does
- 💻 **Example outputs** showing real notebook results
- 💡 **Pro tips** to customize and extend

> **Think of it as a cookbook** — pick a recipe, paste the prompt, and watch your AI agent build a complete notebook on Google's cloud GPUs.

---

## 🔥 Why MCP + Colab? (For Techies)

You already have Colab. You already have an AI agent. **Why connect them via MCP?**

### The Problem

| Without MCP | With MCP |
|---|---|
| Copy-paste code between AI chat and Colab | Agent writes AND runs code directly in Colab |
| Manually switch between windows | One conversation, zero context-switching |
| "Run this locally" = no GPU, OOM errors | Free T4/L4 GPU, 12+ GB RAM, sandboxed |
| Results stuck in chat = lost | Results persist in a shareable notebook |

### The Real Power: Composability

MCP isn't just a Colab remote control. It's a **protocol** — meaning you can chain multiple MCP servers together:

```
Your Agent
  ├── Colab MCP    → Run experiments on free GPUs
  ├── GitHub MCP   → Commit results to a repo
  ├── Notion MCP   → Update project docs automatically
  └── Slack MCP    → Notify your team when done
```

**One prompt. Four tools. Zero manual work.**

### Why Hackers Should Care

| Reason | Details |
|--------|---------|
| 🆓 **Free GPU sandbox** | T4 (15GB VRAM), L4, even A100 on Colab Pro — your agent gets GPU without touching your machine |
| 🔒 **Isolated execution** | Code runs in Google's sandbox, not your local env — safe for untrusted experiments |
| 🤖 **Headless automation** | No browser needed. Your agent controls Colab programmatically via JSON-RPC |
| 🔗 **Multi-MCP pipelines** | Chain Colab + GitHub + filesystem + database MCP servers for end-to-end workflows |
| 📦 **Reproducible artifacts** | Every run produces a `.ipynb` notebook — sharable, version-controllable, re-runnable |
| ⚡ **Agent-native compute** | Your AI agent thinks in code. Now it can also *execute* that code on cloud infra, in the same conversation |

### The Mental Model

```
Before MCP:   Human → Colab (manual)
After MCP:    Human → Agent → Colab (automated)

Before MCP:   "Hey AI, write me a training script" → copy → paste → run → check → repeat
After MCP:    "Train a model on this data" → done. Notebook ready. Results logged.
```

> 💡 **TL;DR for hackers:** Colab MCP turns your AI agent into a cloud compute orchestrator with free GPUs. It's `ssh` for the AI age — except your agent writes the code, runs it, debugs it, and reports back.

---

## 🏗️ How It Works

```mermaid
graph LR
    A[You] -->|Prompt| B[AI Agent]
    B -->|MCP Protocol| C[Colab MCP Server]
    C -->|Creates & Runs| D[Google Colab Notebook]
    D -->|Free GPU/TPU| E[Results & Visualizations]
    
    style A fill:#4285F4,stroke:#333,color:#fff
    style B fill:#EA4335,stroke:#333,color:#fff
    style C fill:#FBBC04,stroke:#333,color:#000
    style D fill:#34A853,stroke:#333,color:#fff
    style E fill:#4285F4,stroke:#333,color:#fff
```

**Compatible AI Agents:** Gemini CLI · Claude Code · Cursor · VS Code Copilot · Any MCP-compatible client

---

## ⚡ Quick Start

### 1. Install the MCP Server

```bash
pip install uv
```

### 2. Add to your agent's MCP config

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

### 3. Pick a recipe and go!

Browse the [Recipe Catalog](#-recipe-catalog) below, copy the prompt, and paste it into your AI agent.

> 📖 **Detailed setup guides:** [Gemini CLI](setup/gemini-cli.md) · [Claude Code](setup/claude-code.md) · [Cursor / VS Code](setup/cursor.md)

---

## 📚 Recipe Catalog

### 📊 Data Analysis

| Recipe | Difficulty | Time | Description |
|--------|-----------|------|-------------|
| [CSV → Insights Report](recipes/data-analysis/csv-to-insights.md) | 🟢 Beginner | ~5 min | Upload any CSV → auto EDA, visualizations, and key insights |
| [API Data Pipeline](recipes/data-analysis/api-data-pipeline.md) | 🟡 Intermediate | ~10 min | Fetch live API data → clean → transform → visualize trends |
| [SQL → Dashboard](recipes/data-analysis/sql-to-dashboard.md) | 🟡 Intermediate | ~10 min | Write SQL queries → pandas → interactive dashboard charts |

### 🤖 Machine Learning

| Recipe | Difficulty | Time | Description |
|--------|-----------|------|-------------|
| [Quick Fine-tune](recipes/ml-training/quick-finetune.md) | 🟡 Intermediate | ~15 min | Fine-tune a HuggingFace model on Colab's free GPU |
| [Hyperparameter Sweep](recipes/ml-training/hyperparameter-sweep.md) | 🔴 Advanced | ~20 min | Automated grid/random search with result visualization |
| [Model Comparison](recipes/ml-training/model-comparison.md) | 🟡 Intermediate | ~15 min | Train & compare 3+ models side-by-side with metrics |

### 🔬 Research

| Recipe | Difficulty | Time | Description |
|--------|-----------|------|-------------|
| [Paper Reproducer](recipes/research/paper-reproducer.md) | 🔴 Advanced | ~30 min | Reproduce ML paper results from scratch on Colab |
| [Literature Review](recipes/research/literature-review.md) | 🟡 Intermediate | ~15 min | Automated survey of papers on any topic with summaries |
| [Experiment Journal](recipes/research/experiment-journal.md) | 🟢 Beginner | ~10 min | Structured experiment tracking with versioned results |

### ⚙️ Automation

| Recipe | Difficulty | Time | Description |
|--------|-----------|------|-------------|
| [Scheduled Scraper](recipes/automation/scheduled-scraper.md) | 🟡 Intermediate | ~10 min | Build a web scraper that runs on Colab's cloud |
| [Report Generator](recipes/automation/report-generator.md) | 🟢 Beginner | ~5 min | Auto-generate weekly/monthly reports from data sources |
| [Data Quality Check](recipes/automation/data-quality-check.md) | 🟡 Intermediate | ~10 min | Validate datasets for completeness, consistency, anomalies |

### 🎓 Education

| Recipe | Difficulty | Time | Description |
|--------|-----------|------|-------------|
| [Tutorial Generator](recipes/education/tutorial-generator.md) | 🟢 Beginner | ~10 min | Generate interactive coding tutorials on any topic |
| [Code Explainer](recipes/education/code-explainer.md) | 🟢 Beginner | ~5 min | Break down complex code into step-by-step explanations |
| [Quiz Maker](recipes/education/quiz-maker.md) | 🟢 Beginner | ~5 min | Auto-generate coding quizzes with solutions |

---

## 🧠 System Prompts

Pre-built personas that make your AI agent excel at specific domains:

| Prompt | Use With |
|--------|----------|
| [Data Analyst](prompts/system-prompts/data-analyst.md) | Data Analysis recipes |
| [ML Engineer](prompts/system-prompts/ml-engineer.md) | ML Training recipes |
| [Researcher](prompts/system-prompts/researcher.md) | Research recipes |
| [Educator](prompts/system-prompts/educator.md) | Education recipes |

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- 📝 Recipe template and format guidelines
- ✅ Quality checklist for new recipes
- 🏷️ How to add new categories

**Every recipe should be something you'd star.** ⭐

---

## 📜 License

MIT © [Jang Trịnh](https://linkedin.com/in/jangtrinh)

---

<p align="center">
  <strong>If this helped you, give it a ⭐ — it helps others discover these recipes!</strong>
  <br /><br />
  <a href="https://linkedin.com/in/jangtrinh">LinkedIn</a> · 
  <a href="https://github.com/googlecolab/colab-mcp">Official Colab MCP</a> · 
  <a href="https://modelcontextprotocol.io">MCP Protocol</a>
</p>
