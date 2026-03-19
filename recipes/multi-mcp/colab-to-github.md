# Recipe: Colab → GitHub (Train + Commit)

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** Multi-MCP Chain
> **Tags:** `colab`, `github`, `pipeline`, `mlops`
> **Colab Advantage:** 🔗 Chain Colab MCP + GitHub MCP for end-to-end ML pipelines

## 🎯 Goal

Chain **Colab MCP + GitHub MCP** — train a model on Colab's GPU, then commit the model card, metrics, and artifacts to a GitHub repository automatically.

## 📝 Prompt Template

```
Using Colab MCP (for training) and GitHub MCP (for version control):

1. [Colab] Setup: Load dataset, configure GPU training
2. [Colab] Train: Fine-tune model, generate metrics
3. [Colab] Export: Save model, metrics.json, model_card.md
4. [GitHub] Create Branch: feature/model-v2 from main
5. [GitHub] Commit: Push model card + metrics to repo
6. [GitHub] PR: Create pull request with training summary
7. [GitHub] Release: Tag version with performance metrics

The AI agent orchestrates both MCP servers in sequence.
```

## 💻 Key Output

```
🤖 Agent Workflow:
1. ✅ [Colab] Trained model — accuracy: 94.2%, loss: 0.18
2. ✅ [Colab] Saved model_card.md + metrics.json
3. ✅ [GitHub] Created branch: feature/model-v2
4. ✅ [GitHub] Committed 3 files to repo
5. ✅ [GitHub] PR #42 created: "Model v2: +3.1% accuracy"
```

## 🏗️ Architecture

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ AI Agent │───▶│ Colab MCP│───▶│GitHub MCP│
│ (Claude) │    │ (Train)  │    │(Commit)  │
└──────────┘    └──────────┘    └──────────┘
     │               │               │
     │          GPU Training    Git Operations
     │          Save Artifacts  Create PR
     └──────── Orchestrates Both ──────┘
```

## 🔗 Related: [Quick Fine-tune](../ml-training/quick-finetune.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
