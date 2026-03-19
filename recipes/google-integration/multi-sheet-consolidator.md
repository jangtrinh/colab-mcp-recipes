# Recipe: Multi-Sheet Data Consolidator

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `sheets`, `merge`, `etl`, `multi-source`
> **Colab Advantage:** 🔗 Native Google auth for accessing multiple Sheets simultaneously

## 🎯 Goal
**Merge data** from multiple Google Sheets — consolidate regional reports, combine team submissions, and create unified datasets.

## 📝 Prompt Template
```
Using Colab MCP, create a multi-sheet consolidator notebook.
**Sheets:** [LIST_OF_SHEET_URLS or "all sheets in a Drive folder"]
1. Connect to all source Sheets
2. Read: Pull data from each, show preview and schema
3. Normalize: Align column names and data types across sheets
4. Merge: Concatenate/join with source tracking column
5. Deduplicate: Handle overlapping records
6. Validate: Check for inconsistencies between sources
7. Output: Write consolidated data to master Sheet + CSV
```

## 💻 Key Output
```python
# Consolidated 5 regional sheets → 12,847 total rows
# Sources: APAC (3,200), EMEA (4,100), Americas (5,547)
# Duplicates removed: 234 | Schema conflicts resolved: 2
# Output: Master Sheet "Consolidated Q4 2024" created ✅
```

## 🔗 Related: [Sheets Analysis](sheets-analysis.md) · [Data Quality Check](../automation/data-quality-check.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
