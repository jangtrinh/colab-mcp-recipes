# Recipe: Email Automation (Gmail API)

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `email`, `gmail`, `automation`
> **Colab Advantage:** ⚡ Google OAuth built-in for Gmail API access

## 🎯 Goal
Automate **email workflows** — send reports, parse inbox, extract data from emails, and set up triggered notifications.

## 📝 Prompt Template
```
Using Colab MCP, create an email automation notebook.
1. Auth: Connect to Gmail API via google.auth
2. Send: Compose and send HTML email with attachments
3. Read: Search inbox, parse emails matching criteria
4. Extract: Pull data from structured emails (invoices, confirmations)
5. Batch: Send personalized emails from CSV contact list
6. Templates: HTML email templates with dynamic content
```

## 💻 Key Output
```python
from googleapiclient.discovery import build
service = build('gmail', 'v1', credentials=creds)
# Sent weekly report to 25 recipients with PDF attachment
# Parsed 150 order confirmation emails → extracted to CSV
```

## 🔗 Related: [Report Generator](../automation/report-generator.md) · [Sheets Analysis](../google-integration/sheets-analysis.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
