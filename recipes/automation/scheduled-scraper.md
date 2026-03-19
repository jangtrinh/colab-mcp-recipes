# Recipe: Scheduled Scraper

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Automation
> **Tags:** `scraping`, `beautifulsoup`, `requests`, `scheduling`, `monitoring`

## 🎯 Goal

Build a **web scraper** that runs on Colab's cloud, extracts structured data from any website, stores results incrementally, and can be re-run on a schedule — no local server needed.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A target URL to scrape
- Google Drive for persistent storage

## 📝 Prompt Template

```
Using Colab MCP, create a web scraping notebook.

**Target URL:** [URL]
**Data to extract:** [DESCRIPTION, e.g. "product names, prices, and ratings"]

1. **Setup**
   - Install requests, beautifulsoup4, lxml, pandas
   - Mount Google Drive for persistent storage
   - Set up logging and error handling

2. **Scraper Function**
   - Fetch page with proper User-Agent header
   - Parse HTML with BeautifulSoup
   - Extract: [FIELDS]
   - Handle pagination (if applicable)
   - Add random delays (1-3s) between requests
   - Retry logic for failed requests

3. **Data Pipeline**
   - Clean extracted data (strip whitespace, convert types)
   - Deduplicate against previously scraped data
   - Append new records to existing CSV on Drive
   - Log: timestamp, records found, new records added

4. **Analysis**
   - Summary statistics of scraped data
   - Change detection: what's new since last run?
   - Price/value trends (if applicable)
   - Visualization of collected data

5. **Schedule Helper**
   - Print instructions for scheduling via:
     - Colab scheduled notebooks
     - GitHub Actions cron trigger
     - Google Apps Script timer

Be respectful: check robots.txt, add delays, identify the scraper.
```

## 💻 Example Output

### Cell 1: Scraper Core

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import time
import random
from datetime import datetime

HEADERS = {
    'User-Agent': 'ColabMCP-Scraper/1.0 (research; https://github.com/your-repo)'
}

def scrape_page(url, delay=True):
    """Fetch and parse a single page."""
    if delay:
        time.sleep(random.uniform(1, 3))

    response = requests.get(url, headers=HEADERS, timeout=30)
    response.raise_for_status()
    soup = BeautifulSoup(response.text, 'lxml')

    items = []
    for card in soup.select('.product-card'):
        items.append({
            'name': card.select_one('.title').text.strip(),
            'price': float(card.select_one('.price').text.replace('$', '')),
            'rating': float(card.select_one('.rating').text),
            'url': card.select_one('a')['href'],
            'scraped_at': datetime.now().isoformat(),
        })

    return items

# Scrape with pagination
all_items = []
for page in range(1, 6):
    url = f"https://example.com/products?page={page}"
    items = scrape_page(url)
    all_items.extend(items)
    print(f"Page {page}: {len(items)} items")

df = pd.DataFrame(all_items)
print(f"\nTotal: {len(df)} items scraped")
```

### Cell 2: Incremental Storage

```python
from google.colab import drive
drive.mount('/content/drive')

STORAGE_PATH = '/content/drive/MyDrive/scraper_data/products.csv'

# Load existing data
try:
    existing = pd.read_csv(STORAGE_PATH)
    print(f"Existing records: {len(existing)}")
except FileNotFoundError:
    existing = pd.DataFrame()
    print("First run — creating new dataset")

# Deduplicate and append
if len(existing) > 0:
    new_records = df[~df['url'].isin(existing['url'])]
else:
    new_records = df

combined = pd.concat([existing, new_records], ignore_index=True)
combined.to_csv(STORAGE_PATH, index=False)

print(f"New records: {len(new_records)}")
print(f"Total records: {len(combined)}")
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **JavaScript rendering** | `"Use selenium or playwright for JS-heavy sites"` |
| **API alternative** | `"Check if the site has an API before scraping HTML"` |
| **Email alerts** | `"Send email when price drops below [THRESHOLD]"` |
| **Multi-site** | `"Scrape from [URL1] and [URL2], merge results"` |
| **Export formats** | `"Also save as JSON and SQLite"` |

## 🔗 Related Recipes

- [API Data Pipeline](../data-analysis/api-data-pipeline.md) — for sites with APIs
- [Data Quality Check](data-quality-check.md) — validate scraped data
- [Report Generator](report-generator.md) — auto-report on scraped data

---

← [Back to Catalog](../../README.md#-recipe-catalog)
