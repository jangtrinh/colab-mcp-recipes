# Recipe: Regex Tester & Explainer

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `regex`, `pattern`, `testing`, `education`
> **Colab Advantage:** ⚡ Zero-setup Python `re` module — instant regex testing

## 🎯 Goal
Build a **regex playground** — test patterns against text, explain what each part does, generate regexes from examples, and learn through exercises.

## 📝 Prompt Template
```
Using Colab MCP, create a regex tester notebook.
1. Tester: Input pattern + text, show all matches with positions
2. Explainer: Break down complex regex into plain English
3. Generator: Provide example strings → auto-generate matching regex
4. Library: 20 common regex patterns (email, URL, phone, date, IP)
5. Exercises: 10 regex challenges with test cases
6. Visualizer: Highlight matched portions in context
```

## 💻 Key Output
```python
import re
pattern = r'(\d{4})-(\d{2})-(\d{2})'
text = "Meeting on 2024-03-15 and 2024-04-20"
matches = re.findall(pattern, text)
# Found 2 matches: ('2024','03','15'), ('2024','04','20')
# Explanation: 4 digits, dash, 2 digits, dash, 2 digits (ISO date format)
```

## 🔗 Related: [Code Explainer](code-explainer.md) · [Tutorial Generator](tutorial-generator.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
