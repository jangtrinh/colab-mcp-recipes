# Recipe: CSV → Insights Report

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** Data Analysis
> **Tags:** `csv`, `eda`, `visualization`, `pandas`, `seaborn`

## 🎯 Goal

Upload any CSV file and get a complete **Exploratory Data Analysis (EDA) notebook** with summary statistics, visualizations, anomaly detection, and actionable insights — all generated automatically on Google Colab.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A CSV file — either:
  - A **public URL** to a CSV
  - A file on **Google Drive**
  - A well-known dataset name (e.g., "Titanic", "Iris")

## 📝 Prompt Template

```
Using Colab MCP, create a comprehensive data analysis notebook for the dataset at [CSV_URL_OR_NAME].

Structure the notebook with these sections:

1. **Setup & Data Loading**
   - Install/import pandas, matplotlib, seaborn, numpy
   - Load the dataset and display first 5 rows

2. **Data Overview**
   - Shape, dtypes, memory usage
   - Missing values heatmap
   - Duplicate row count

3. **Statistical Summary**
   - describe() for numeric columns
   - value_counts() for categorical columns (top 10)
   - Skewness and kurtosis for numeric features

4. **Visualizations** (use seaborn darkgrid theme)
   - Distribution plots for all numeric columns
   - Correlation heatmap with annotations
   - Box plots to identify outliers
   - Top categorical features bar charts
   - Pairplot for top 4 correlated features

5. **Key Insights**
   - Write 5+ bullet points summarizing findings
   - Flag any data quality issues
   - Suggest next steps for deeper analysis

Use professional formatting with markdown headers between sections.
Set figure sizes to (12, 6) for readability.
```

## 🔄 What the Agent Does

1. **Creates a new Colab notebook** with a descriptive title
2. **Adds a setup cell** — imports pandas, seaborn, matplotlib, numpy
3. **Loads the CSV** — handles URLs, Drive mounts, or built-in datasets
4. **Generates 8-10 code cells** — each with a specific analysis task
5. **Adds markdown cells** between sections for narrative flow
6. **Executes all cells** — producing live outputs and charts
7. **Writes insights** based on the actual computed results

## 💻 Example Output

### Cell 1: Setup & Load

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="darkgrid")
plt.rcParams['figure.figsize'] = (12, 6)

# Load dataset
df = pd.read_csv("https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv")
print(f"Dataset: {df.shape[0]} rows × {df.shape[1]} columns")
df.head()
```

**Output:**
```
Dataset: 891 rows × 12 columns

   PassengerId  Survived  Pclass  ...     Fare Cabin  Embarked
0            1         0       3  ...   7.2500   NaN         S
1            2         1       1  ...  71.2833   B5          C
2            3         1       3  ...   7.9250   NaN         S
3            4         1       1  ...  53.1000  C123         S
4            5         0       3  ...   8.0500   NaN         S
```

### Cell 2: Missing Values

```python
# Missing values analysis
missing = df.isnull().sum()
missing_pct = (missing / len(df) * 100).round(1)
missing_df = pd.DataFrame({'Count': missing, 'Percent': missing_pct})
print(missing_df[missing_df['Count'] > 0].sort_values('Percent', ascending=False))

# Missing values heatmap
plt.figure(figsize=(12, 4))
sns.heatmap(df.isnull(), cbar=True, yticklabels=False, cmap='YlOrRd')
plt.title('Missing Values Heatmap')
plt.tight_layout()
plt.show()
```

**Output:**
```
         Count  Percent
Cabin      687     77.1
Age        177     19.9
Embarked     2      0.2
```

### Cell 3: Correlation Heatmap

```python
plt.figure(figsize=(10, 8))
numeric_df = df.select_dtypes(include=[np.number])
corr = numeric_df.corr()
mask = np.triu(np.ones_like(corr, dtype=bool))
sns.heatmap(corr, mask=mask, annot=True, fmt='.2f', cmap='RdBu_r',
            center=0, square=True, linewidths=0.5)
plt.title('Feature Correlation Matrix')
plt.tight_layout()
plt.show()
```

### Cell 4: Key Insights (Markdown)

```markdown
## 📊 Key Insights

1. **High missing data**: `Cabin` has 77% missing values — consider dropping or engineering
2. **Survival correlation**: `Fare` (0.26) and `Pclass` (-0.34) show strongest correlation with survival
3. **Age distribution**: Right-skewed, median ~28 years, 20% missing — imputation needed
4. **Class imbalance**: 62% did not survive vs 38% survived
5. **Outliers detected**: `Fare` has extreme outliers (max $512 vs median $14)

### Recommended Next Steps
- Impute `Age` using median by `Pclass`
- Drop `Cabin` or create `HasCabin` binary feature
- Investigate `Fare` outliers — likely first-class family tickets
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Dark theme charts** | `"Use plt.style.use('dark_background')"` |
| **Specific columns only** | `"Focus analysis on columns: [col1, col2, col3]"` |
| **Time series** | `"Treat [column] as datetime and add trend analysis"` |
| **Large datasets** | `"Sample 10,000 rows for visualization, full data for stats"` |
| **Export results** | `"Save all charts as PNG files and summary as CSV"` |

## 🔗 Related Recipes

- [API Data Pipeline](api-data-pipeline.md) — fetch live data before analysis
- [Data Quality Check](../automation/data-quality-check.md) — validate data integrity
- [Report Generator](../automation/report-generator.md) — schedule recurring analysis

---

← [Back to Catalog](../../README.md#-recipe-catalog)
