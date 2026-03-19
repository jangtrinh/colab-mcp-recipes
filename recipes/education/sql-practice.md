# Recipe: SQL Practice Environment

> **Difficulty:** 🟢 Beginner · **Time:** ~10 min · **Tags:** `sql`, `sqlite`, `exercises`, `education`
> **Colab Advantage:** ⚡ SQLite built-in — no database server needed

## 🎯 Goal
Create an interactive **SQL learning environment** — pre-loaded databases, graduated exercises, and auto-graded queries.

## 📝 Prompt Template
```
Using Colab MCP, create a SQL practice notebook.
1. Setup: Create SQLite database with 5 related tables (e-commerce schema)
2. Schema: Display ER diagram and table descriptions
3. Exercises (10 levels):
   - SELECT basics → JOINs → GROUP BY → Subqueries → Window functions
4. Auto-Grade: Compare query output to expected result
5. Hints: Progressive hints per exercise
6. Challenge: 3 real-world business questions to solve with SQL
```

## 💻 Key Output
```python
import sqlite3
conn = sqlite3.connect(':memory:')
# Created 5 tables: customers, orders, products, order_items, reviews
# 10 exercises: 4 easy, 3 medium, 3 hard
# Auto-grading: ✅ 8/10 correct, ❌ Q7 (missing GROUP BY), ❌ Q9 (wrong JOIN)
```

## 🔗 Related: [Tutorial Generator](tutorial-generator.md) · [SQL → Dashboard](../data-analysis/sql-to-dashboard.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
