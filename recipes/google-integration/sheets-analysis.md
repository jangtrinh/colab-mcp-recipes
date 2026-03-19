# Recipe: Sheets → Analysis → Sheets

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Tags:** `gspread`, `sheets`, `etl`
> **Colab Advantage:** 🔗 Native Google auth — seamless Sheets read/write

## 🎯 Goal
Pull data from **Google Sheets**, analyze with pandas, and write results back — closing the loop without manual data export.

## 📝 Prompt Template
```
Using Colab MCP, create a Sheets analysis notebook.
**Sheet URL:** [GOOGLE_SHEET_URL]
1. Auth: Connect to Sheets via gspread + google.auth
2. Read: Pull all data into pandas DataFrame
3. Analysis: Clean, compute metrics, generate insights
4. Write Back: Push results to a new sheet tab
5. Charts: Create Sheets-native charts via API (optional)
```

## 💻 Key Output
```python
import gspread
from google.colab import auth
auth.authenticate_user()
gc = gspread.authorize(GoogleCredentials.get_application_default())
ws = gc.open_by_url(sheet_url).sheet1
df = pd.DataFrame(ws.get_all_records())
# Read 2,500 rows from "Sales Data" sheet
# Computed 12 metrics → Written to new "Analysis Results" tab
```

## 🔗 Related: [CSV → Insights](../data-analysis/csv-to-insights.md) · [Form Responses Analyzer](form-responses-analyzer.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
