# Recipe: Data Quality Check

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Automation
> **Tags:** `data-quality`, `validation`, `anomaly`, `great-expectations`, `monitoring`

## 🎯 Goal

Run a comprehensive **data quality audit** on any dataset — checking completeness, consistency, validity, uniqueness, and timeliness — then generate a pass/fail report with actionable fix recommendations.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A dataset (CSV, database table, or API endpoint)

## 📝 Prompt Template

```
Using Colab MCP, create a data quality check notebook.

**Dataset:** [CSV_URL or DESCRIPTION]
**Expected Schema:** [COLUMNS and TYPES, or "infer from data"]

Run these quality checks:

1. **Completeness Checks**
   - Missing values per column (count and %)
   - Rows with ANY missing value
   - Required fields that must never be null: [LIST]

2. **Validity Checks**
   - Data type validation (strings, numbers, dates)
   - Range checks (e.g., age 0-120, price > 0)
   - Format checks (emails, phone numbers, URLs)
   - Enum checks (status must be in [active, inactive, pending])

3. **Uniqueness Checks**
   - Duplicate rows (full and partial)
   - Primary key uniqueness: [KEY_COLUMN]
   - Near-duplicates (fuzzy matching)

4. **Consistency Checks**
   - Cross-field rules (end_date > start_date)
   - Referential integrity between columns
   - Outlier detection (IQR method + Z-score)
   - Statistical distribution checks

5. **Timeliness Checks**
   - Data freshness (most recent record date)
   - Gaps in time series
   - Expected frequency vs actual

6. **Report Card**
   - Overall score: A-F grade
   - Per-dimension scores (completeness, validity, etc.)
   - Top 10 critical issues ranked by impact
   - Fix recommendations for each issue
   - HTML badge: PASS ✅ / WARNING ⚠️ / FAIL ❌
```

## 💻 Example Output

### Cell 1: Quality Report Card

```python
quality_scores = {
    'Completeness': {'score': 87, 'grade': 'B+', 'issues': 2},
    'Validity': {'score': 94, 'grade': 'A', 'issues': 1},
    'Uniqueness': {'score': 99, 'grade': 'A+', 'issues': 0},
    'Consistency': {'score': 78, 'grade': 'C+', 'issues': 3},
    'Timeliness': {'score': 95, 'grade': 'A', 'issues': 0},
}

overall = sum(d['score'] for d in quality_scores.values()) / len(quality_scores)

print("═" * 50)
print(f"    DATA QUALITY REPORT CARD")
print(f"    Overall Score: {overall:.0f}/100 ({'PASS ✅' if overall >= 80 else 'FAIL ❌'})")
print("═" * 50)

for dim, data in quality_scores.items():
    bar = "█" * (data['score'] // 5) + "░" * (20 - data['score'] // 5)
    print(f"  {dim:15s} {bar} {data['score']}% ({data['grade']}) "
          f"{'⚠️ ' + str(data['issues']) + ' issues' if data['issues'] else '✅'}")
```

**Output:**
```
══════════════════════════════════════════════════
    DATA QUALITY REPORT CARD
    Overall Score: 91/100 (PASS ✅)
══════════════════════════════════════════════════
  Completeness    █████████████████░░░ 87% (B+) ⚠️ 2 issues
  Validity        ██████████████████░░ 94% (A)  ⚠️ 1 issues
  Uniqueness      ███████████████████░ 99% (A+) ✅
  Consistency     ███████████████░░░░░ 78% (C+) ⚠️ 3 issues
  Timeliness      ███████████████████░ 95% (A)  ✅
```

### Cell 2: Critical Issues

```python
issues = pd.DataFrame([
    {'Priority': '🔴 HIGH', 'Dimension': 'Completeness', 'Column': 'email',
     'Issue': '12.3% missing values', 'Impact': '1,847 records',
     'Fix': 'Require email at signup form validation'},
    {'Priority': '🔴 HIGH', 'Dimension': 'Consistency', 'Column': 'end_date',
     'Issue': '34 records where end_date < start_date', 'Impact': 'Invalid date ranges',
     'Fix': 'Add CHECK constraint: end_date >= start_date'},
    {'Priority': '🟡 MED', 'Dimension': 'Validity', 'Column': 'phone',
     'Issue': '89 phone numbers with wrong format', 'Impact': 'Contact failures',
     'Fix': 'Apply regex validation: +[country][number]'},
    {'Priority': '🟡 MED', 'Dimension': 'Consistency', 'Column': 'price',
     'Issue': '7 outliers (>3σ from mean)', 'Impact': 'Skewed analytics',
     'Fix': 'Review manually: IDs [45, 892, 1203, ...]'},
])

print(issues.to_markdown(index=False))
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Great Expectations** | `"Use Great Expectations library for enterprise-grade checks"` |
| **Automated fix** | `"Auto-fix issues where possible (impute, trim, convert)"` |
| **Slack alert** | `"Send Slack notification if score drops below 80"` |
| **Historical** | `"Track quality scores over time, show trend chart"` |
| **CI/CD gate** | `"Exit with error code 1 if FAIL, for pipeline integration"` |

## 🔗 Related Recipes

- [CSV → Insights Report](../data-analysis/csv-to-insights.md) — analyze after quality check
- [Report Generator](report-generator.md) — include quality metrics in reports
- [Scheduled Scraper](scheduled-scraper.md) — validate scraped data automatically

---

← [Back to Catalog](../../README.md#-recipe-catalog)
