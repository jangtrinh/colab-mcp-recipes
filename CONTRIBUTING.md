# Contributing to Colab MCP Recipes

Thank you for your interest in contributing! This project thrives on community recipes. Whether you're fixing a typo or adding a brand-new workflow, we appreciate your help.

## 📝 Adding a New Recipe

### 1. Choose your category

| Category | Path | Focus |
|----------|------|-------|
| Data Analysis | `recipes/data-analysis/` | EDA, visualization, pipelines |
| Data Science | `recipes/data-science/` | Forecasting, clustering, statistics |
| ML Training | `recipes/ml-training/` | Models, tuning, evaluation |
| GPU Computing | `recipes/gpu-computing/` | NLP, speech, video, pose estimation |
| Generative AI | `recipes/generative-ai/` | LLMs, diffusion, RAG, embeddings |
| Computer Vision | `recipes/cv/` | Segmentation, OCR, super-resolution |
| Google Integration | `recipes/google-integration/` | Drive, Sheets, BigQuery, Vertex AI |
| Research | `recipes/research/` | Papers, experiments, surveys |
| Automation | `recipes/automation/` | Scrapers, reports, monitoring |
| Education | `recipes/education/` | Tutorials, explainers, quizzes |
| Utility | `recipes/utility/` | Email, QR codes, price tracking |
| Security | `recipes/security/` | PII detection, encryption, JWT |
| Multi-MCP | `recipes/multi-mcp/` | Multi-server chain workflows |

> **New category?** Open a discussion first so we can align on scope.

### 2. Use the recipe template

Every recipe **must** follow this structure:

```markdown
# Recipe: [Your Title]

> **Difficulty:** 🟢 Beginner | 🟡 Intermediate | 🔴 Advanced
> **Time:** ~X min · **Category:** [category] · **Tags:** `tag1`, `tag2`

## 🎯 Goal

One paragraph: what does this recipe produce?

## 📋 Prerequisites

- What the user needs before starting
- Required data, APIs, accounts

## 📝 Prompt Template

\```
The exact prompt to paste into your AI agent.
Use [PLACEHOLDERS] for user-customizable parts.
\```

## 🔄 What the Agent Does

Step-by-step breakdown:
1. First, the agent...
2. Then it...
3. Finally...

## 💻 Example Output

Show real code cells and their outputs.

## 💡 Tips & Variations

- How to customize
- Advanced modifications
- Common pitfalls

## 🔗 Related Recipes

- Links to complementary recipes
```

### 3. Quality checklist

Before submitting, verify:

- [ ] **Prompt actually works** — tested with at least one MCP-compatible agent
- [ ] **Example output is real** — not hypothetical, actually generated
- [ ] **All 7 sections present** — Goal, Prerequisites, Prompt, Steps, Example, Tips, Related
- [ ] **File naming** — lowercase, hyphens: `my-recipe-name.md`
- [ ] **Cross-links** — related recipes link to existing files
- [ ] **No hardcoded paths** — use `[PLACEHOLDERS]` for user-specific values

### 4. Submit a PR

1. Fork this repository
2. Create a branch: `recipe/your-recipe-name`
3. Add your recipe file
4. Update the recipe catalog table in `README.md`
5. Open a PR with a clear description

## 🐛 Reporting Issues

- **Recipe doesn't work?** Open an issue with the agent you used and the error message
- **Suggestion?** Open a discussion

## 📏 Style Guide

- **Tone:** Friendly, practical, no jargon
- **Code blocks:** Always specify the language (`python`, `bash`, `json`)
- **Emojis:** Use sparingly for section headers only
- **Line length:** Keep prose under 100 characters per line

## 🙏 Code of Conduct

Be kind, be helpful, be constructive. We're all here to learn and build together.

---

**Questions?** Open a discussion or reach out to [@jangtrinh](https://linkedin.com/in/jangtrinh).
