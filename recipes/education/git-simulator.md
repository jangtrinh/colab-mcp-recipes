# Recipe: Git Workflow Simulator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `git`, `version-control`, `teaching`, `simulation`
> **Colab Advantage:** ⚡ Sand-boxed Git repos — safe to experiment without breaking anything

## 🎯 Goal
Teach **Git workflows** interactively — simulate branching, merging, rebasing, and conflict resolution in a safe sandbox.

## 📝 Prompt Template
```
Using Colab MCP, create a Git workflow simulator notebook.
1. Setup: Initialize demo repos with sample commits
2. Basics: init, add, commit, log — with visual commit history
3. Branching: Create branches, switch, visualize branch tree
4. Merging: Fast-forward, 3-way merge, squash — show diff
5. Conflicts: Simulate and resolve merge conflicts step-by-step
6. Workflows: GitFlow, GitHub Flow, Trunk-Based (side-by-side)
7. Interactive: Student runs commands → sees tree update
```

## 💻 Key Output
```python
!git log --oneline --graph --all
# * 4a2b3c1 (HEAD -> feature/login) Add login page
# | * 7d8e9f0 (main) Update homepage
# |/
# * 1a2b3c4 Initial commit
# Conflict simulated ✅ → Resolved → Merged ✅
```

## 🔗 Related: [Code Explainer](code-explainer.md) · [Tutorial Generator](tutorial-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
