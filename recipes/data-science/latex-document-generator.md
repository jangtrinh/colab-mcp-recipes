# Recipe: LaTeX Document Generator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `latex`, `academic`, `pdf`, `report`
> **Colab Advantage:** ⚡ texlive pre-installed on Colab — no local LaTeX setup needed

## 🎯 Goal
Generate **publication-quality PDF documents** — academic papers, reports, resumes — from data using LaTeX templates.

## 📝 Prompt Template
```
Using Colab MCP, create a LaTeX document generator notebook.
1. Setup: Verify pdflatex available. Install any extra packages.
2. Templates: Generate 3 document types
   - Academic paper (IEEE/ACM format)
   - Technical report (company style)
   - CV/Resume (modern design)
3. Dynamic Content: Insert Python-computed results into LaTeX
4. Tables: Convert pandas DataFrame → LaTeX table
5. Figures: Embed matplotlib charts into document
6. Compile: LaTeX → PDF, display inline
7. Export: Save PDFs to Drive
```

## 💻 Key Output
```python
latex_content = r"""
\documentclass[twocolumn]{article}
\title{Analysis Results: Q4 2024}
\begin{document}
\maketitle
Revenue increased by """ + f"{change:.1f}" + r"""\% in Q4...
\end{document}
"""
with open('report.tex', 'w') as f: f.write(latex_content)
!pdflatex report.tex  # Compiles in 2s on Colab
```

## 🔗 Related: [Report Generator](../automation/report-generator.md) · [Presentation Slides](presentation-slides.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
