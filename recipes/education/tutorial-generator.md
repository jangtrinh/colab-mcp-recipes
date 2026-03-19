# Recipe: Tutorial Generator

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Category:** Education
> **Tags:** `tutorial`, `teaching`, `interactive`, `beginner-friendly`, `step-by-step`

## 🎯 Goal

Generate a **complete, interactive coding tutorial** on any topic — with explanations, runnable examples, exercises, and solutions — ready to share with students or publish as educational material.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A topic to teach

## 📝 Prompt Template

```
Using Colab MCP, create an interactive tutorial notebook.

**Topic:** [TOPIC, e.g. "Introduction to Pandas for Data Analysis"]
**Audience:** [beginner | intermediate | advanced]
**Duration:** [30 min | 1 hour | 2 hours] of student time

1. **Welcome Section**
   - Title with emoji
   - Learning objectives (3-5 bullet points)
   - Prerequisites (what the student should already know)
   - How to use this notebook (run cells top-to-bottom)

2. **Concept Sections** (3-5 sections, progressive difficulty)
   Each section:
   - 📘 Concept explanation (2-3 paragraphs, use analogies)
   - 💻 Live demo code (runnable, with output)
   - 🧪 Try it yourself (exercise with hints)
   - ✅ Solution (hidden in collapsed section or separate cell)

3. **Practice Challenges**
   - 3 graduated challenges (easy → medium → hard)
   - Each with starter code template
   - Expected output shown
   - Hints available

4. **Cheat Sheet**
   - Summary table of all functions/concepts covered
   - Common patterns and syntax

5. **Next Steps**
   - What to learn next
   - Recommended resources
   - Link to advanced tutorial

Use clear, encouraging language.
Add markdown tips and warnings boxes.
Every code cell should be independently runnable.
```

## 💻 Example Output

### Cell 1: Welcome

```markdown
# 🐼 Introduction to Pandas — Your First Data Adventure

## 🎯 What You'll Learn
By the end of this tutorial, you will:
- ✅ Load data from CSV files and APIs
- ✅ Explore datasets with describe(), info(), and shape
- ✅ Filter, sort, and group data like a pro
- ✅ Create beautiful visualizations
- ✅ Export your analysis results

## 📋 Prerequisites
- Basic Python (variables, loops, functions)
- No pandas experience needed!

## 🚀 How to Use This Notebook
1. Read the explanations in each section
2. Run the demo code cells (Shift+Enter)
3. Try the exercises yourself
4. Check your answers with the solution cells
5. Have fun! 🎉

> 💡 **Tip:** If you get stuck, read the hint first before looking at the solution.
```

### Cell 2: Concept Section

```markdown
## 📘 Section 1: Creating DataFrames

A DataFrame is like a spreadsheet in Python. Imagine an Excel table where:
- Each **column** has a name (like a header)
- Each **row** is a record (like a data entry)
- You can do math, filter, and sort — but with code!

Let's create our first DataFrame:
```

```python
import pandas as pd

# Create a DataFrame from a dictionary
students = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie', 'Diana'],
    'age': [22, 25, 23, 21],
    'grade': ['A', 'B+', 'A-', 'A'],
    'score': [95, 87, 91, 98]
})

print("Our first DataFrame:")
students
```

### Cell 3: Exercise

```markdown
## 🧪 Try It Yourself!

Create a DataFrame called `movies` with these columns:
- `title`: at least 4 movie names
- `year`: release year
- `rating`: a number from 1-10

Then display:
1. The full DataFrame
2. Just the titles
3. Movies with rating > 7
```

```python
# YOUR CODE HERE
# Hint: Follow the same pattern as the students DataFrame above!
movies = pd.DataFrame({
    # Add your data...
})
```

### Cell 4: Solution

```python
# ✅ SOLUTION
movies = pd.DataFrame({
    'title': ['Inception', 'The Matrix', 'Interstellar', 'Parasite'],
    'year': [2010, 1999, 2014, 2019],
    'rating': [8.8, 8.7, 8.6, 8.5]
})

print("1. Full DataFrame:")
display(movies)

print("\n2. Just titles:")
print(movies['title'].tolist())

print("\n3. Rating > 7:")
display(movies[movies['rating'] > 7])
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Workshop format** | `"Add timebox markers: '⏱️ 10 minutes for this section'"` |
| **Video companion** | `"Include YouTube embed links for visual learners"` |
| **Assessment** | `"Add a graded quiz at the end with scoring"` |
| **Bilingual** | `"Include explanations in both English and [LANGUAGE]"` |
| **Project-based** | `"Build toward a capstone project throughout"` |

## 🔗 Related Recipes

- [Code Explainer](code-explainer.md) — break down complex code for teaching
- [Quiz Maker](quiz-maker.md) — generate assessment materials
- [Experiment Journal](../research/experiment-journal.md) — track learning experiments

---

← [Back to Catalog](../../README.md#-recipe-catalog)
