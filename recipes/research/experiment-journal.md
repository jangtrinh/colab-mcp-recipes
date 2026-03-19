# Recipe: Experiment Journal

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Category:** Research
> **Tags:** `experiment`, `tracking`, `journal`, `reproducibility`, `versioning`

## 🎯 Goal

Create a **structured experiment tracking notebook** that logs hypotheses, parameters, results, and learnings — making all your ML experiments reproducible and organized.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A model/experiment you want to track
- Optional: Google Drive for persistent storage

## 📝 Prompt Template

```
Using Colab MCP, create an experiment journal notebook.

**Project:** [PROJECT_NAME]
**Experiment:** [EXPERIMENT_DESCRIPTION]

1. **Journal Setup**
   - Create a structured experiment log system
   - Mount Google Drive for persistent storage
   - Define experiment schema (id, date, hypothesis, params, results, notes)

2. **Experiment Template**
   - Markdown template for each experiment entry:
     - Experiment ID and date
     - Hypothesis (what you expect)
     - Configuration (all hyperparameters)
     - Results (metrics + plots)
     - Conclusion (confirm/reject hypothesis)
     - Next steps

3. **Auto-Logging System**
   - Function to capture: system info, git hash, package versions
   - Auto-log start/end time, GPU memory usage
   - Save results to CSV/JSON on Drive

4. **Experiment Comparison**
   - Table comparing all past experiments
   - Line chart: metric progression across experiments
   - Highlight best experiment

5. **Templates for Common Patterns**
   - A/B test template
   - Ablation study template
   - Scaling experiment template

Make the journal append-only — new experiments add to existing log.
Include a "Quick Entry" cell for rapid experiment logging.
```

## 💻 Example Output

### Cell 1: Quick Entry

```python
# ═══════════════════════════════════════════════
# EXPERIMENT ENTRY — Fill in and run
# ═══════════════════════════════════════════════

experiment = {
    "id": "EXP-007",
    "date": datetime.now().isoformat(),
    "hypothesis": "Adding dropout 0.3 will reduce overfitting by >5%",
    "config": {
        "model": "ResNet-18",
        "dataset": "CIFAR-10",
        "epochs": 50,
        "lr": 0.001,
        "batch_size": 64,
        "dropout": 0.3,  # <-- Variable under test
        "optimizer": "Adam",
    },
    "results": {
        "train_acc": 0.9823,
        "val_acc": 0.9412,       # Previous: 0.8934
        "test_acc": 0.9387,
        "train_loss": 0.0521,
        "val_loss": 0.1823,      # Previous: 0.3412
        "overfitting_gap": 0.041, # Previous: 0.089
    },
    "conclusion": "CONFIRMED — Dropout 0.3 reduced overfitting gap from 8.9% to 4.1%",
    "next_steps": "Try dropout schedule (0.1→0.3→0.5 across layers)",
}

log_experiment(experiment)  # Appends to Drive CSV
print(f"✅ Logged {experiment['id']}: {experiment['conclusion']}")
```

### Cell 2: Experiment History

```python
history = load_experiment_log()  # From Google Drive CSV

print(f"📊 {len(history)} experiments logged\n")
print(history[['id', 'date', 'hypothesis', 'test_acc', 'conclusion']]
      .to_markdown(index=False))
```

**Output:**
```
📊 7 experiments logged

| id      | date       | hypothesis                          | test_acc | conclusion   |
|---------|------------|-------------------------------------|----------|--------------|
| EXP-001 | 2026-03-10 | Baseline ResNet-18 on CIFAR-10      | 0.8891   | Baseline set |
| EXP-002 | 2026-03-11 | LR 0.01 → faster convergence        | 0.8734   | REJECTED     |
| EXP-003 | 2026-03-11 | Data augment → better generalization| 0.9102   | CONFIRMED    |
| ...     | ...        | ...                                 | ...      | ...          |
| EXP-007 | 2026-03-19 | Dropout 0.3 → reduce overfitting    | 0.9387   | CONFIRMED    |
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **WandB integration** | `"Also log to Weights & Biases for team visibility"` |
| **Auto-versioning** | `"Git-tag each experiment with its config hash"` |
| **Slack notifications** | `"Send a Slack message when experiments complete"` |
| **LaTeX export** | `"Generate a LaTeX table of results for paper"` |

## 🔗 Related Recipes

- [Hyperparameter Sweep](../ml-training/hyperparameter-sweep.md) — auto-generate experiment entries
- [Model Comparison](../ml-training/model-comparison.md) — structured multi-model testing
- [Paper Reproducer](paper-reproducer.md) — track reproduction experiments

---

← [Back to Catalog](../../README.md#-recipe-catalog)
