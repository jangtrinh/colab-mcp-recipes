# Recipe: Report Generator

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** Automation
> **Tags:** `report`, `pdf`, `email`, `automated`, `template`

## 🎯 Goal

Automatically generate a **formatted business/data report** from raw data — complete with charts, KPIs, insights, and export to PDF or HTML that can be emailed or shared.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A data source (CSV, API, database, or Google Sheet)

## 📝 Prompt Template

```
Using Colab MCP, create an automated report generator notebook.

**Data Source:** [CSV_URL or DESCRIPTION]
**Report Type:** [weekly | monthly | quarterly | custom]
**Audience:** [executive | technical | both]

1. **Data Loading**
   - Load data from [SOURCE]
   - Filter to reporting period
   - Print date range and record count

2. **KPI Calculations**
   - Total revenue / metric
   - Period-over-period change (%)
   - Goal attainment (if targets provided)
   - Top/bottom performers

3. **Visualizations**
   - Trend chart (primary metric over time)
   - Category breakdown (bar or pie)
   - Performance heatmap
   - Top 10 ranking table

4. **Narrative Generation**
   - Executive summary (3-4 sentences)
   - Key wins and concerns
   - Recommended actions

5. **Export**
   - Render as clean HTML with inline styles
   - Convert to PDF using weasyprint
   - Save to Google Drive
   - Print shareable link

Style the report with professional formatting:
- Company-style header with date range
- Clean typography (system fonts)
- Consistent color scheme
- Page breaks between sections
```

## 💻 Example Output

### Cell 1: Report Generation

```python
from datetime import datetime, timedelta
import pandas as pd

# Config
REPORT_PERIOD = "Weekly"
END_DATE = datetime.now()
START_DATE = END_DATE - timedelta(days=7)

df = pd.read_csv("sales_data.csv", parse_dates=['date'])
period_data = df[(df['date'] >= START_DATE) & (df['date'] <= END_DATE)]
prev_data = df[(df['date'] >= START_DATE - timedelta(days=7)) & (df['date'] < START_DATE)]

# KPIs
revenue = period_data['revenue'].sum()
prev_revenue = prev_data['revenue'].sum()
change = ((revenue - prev_revenue) / prev_revenue) * 100

orders = len(period_data)
avg_order = revenue / orders

print(f"📊 {REPORT_PERIOD} Report: {START_DATE:%b %d} — {END_DATE:%b %d, %Y}")
print(f"Revenue:    ${revenue:,.0f} ({change:+.1f}%)")
print(f"Orders:     {orders:,}")
print(f"Avg Order:  ${avg_order:,.2f}")
```

### Cell 2: HTML Report Template

```python
html_report = f"""
<html>
<body style="font-family: -apple-system, sans-serif; max-width: 800px; margin: 0 auto; padding: 40px;">
  <div style="border-bottom: 3px solid #2563eb; padding-bottom: 20px; margin-bottom: 30px;">
    <h1 style="margin: 0; color: #1e293b;">{REPORT_PERIOD} Performance Report</h1>
    <p style="color: #64748b; margin: 5px 0;">
      {START_DATE:%B %d} — {END_DATE:%B %d, %Y}
    </p>
  </div>

  <div style="display: flex; gap: 20px; margin: 30px 0;">
    <div style="flex: 1; padding: 20px; background: #f0f9ff; border-radius: 12px;">
      <div style="color: #64748b; font-size: 14px;">Revenue</div>
      <div style="font-size: 28px; font-weight: bold; color: #1e293b;">${revenue:,.0f}</div>
      <div style="color: {'#16a34a' if change > 0 else '#dc2626'};">{change:+.1f}% vs last week</div>
    </div>
    <div style="flex: 1; padding: 20px; background: #f0fdf4; border-radius: 12px;">
      <div style="color: #64748b; font-size: 14px;">Orders</div>
      <div style="font-size: 28px; font-weight: bold; color: #1e293b;">{orders:,}</div>
    </div>
    <div style="flex: 1; padding: 20px; background: #fffbeb; border-radius: 12px;">
      <div style="color: #64748b; font-size: 14px;">Avg Order Value</div>
      <div style="font-size: 28px; font-weight: bold; color: #1e293b;">${avg_order:,.2f}</div>
    </div>
  </div>

  <!-- Charts embedded as base64 images -->
  <h2 style="color: #1e293b;">Revenue Trend</h2>
  <img src="data:image/png;base64,{trend_chart_b64}" style="width: 100%;" />

  <h2 style="color: #1e293b;">Executive Summary</h2>
  <p>Revenue increased {change:+.1f}% week-over-week, driven by strong performance
  in the Electronics category. Order volume remains steady with a slight uptick in
  average order value.</p>
</body>
</html>
"""

# Save and display
with open('report.html', 'w') as f:
    f.write(html_report)

from IPython.display import HTML
HTML(html_report)
```

### Cell 3: PDF Export

```python
!pip install -q weasyprint

from weasyprint import HTML as WPHTML

WPHTML(string=html_report).write_pdf('report.pdf')

# Save to Drive
import shutil
shutil.copy('report.pdf', '/content/drive/MyDrive/reports/weekly_report.pdf')
print("✅ PDF saved to Google Drive")
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Google Sheets source** | `"Pull data from Google Sheet [URL] using gspread"` |
| **Email delivery** | `"Send the PDF via Gmail using smtplib"` |
| **Multi-page** | `"Add page breaks between sections for print"` |
| **Comparison mode** | `"Include last month's metrics side-by-side"` |
| **Interactive** | `"Use Plotly for interactive charts (HTML only)"` |

## 🔗 Related Recipes

- [CSV → Insights Report](../data-analysis/csv-to-insights.md) — deep analysis before reporting
- [Scheduled Scraper](scheduled-scraper.md) — automate data collection
- [Data Quality Check](data-quality-check.md) — validate data before reporting

---

← [Back to Catalog](../../README.md#-recipe-catalog)
