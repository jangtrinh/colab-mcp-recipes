# Recipe: API Data Pipeline

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** Data Analysis
> **Tags:** `api`, `pipeline`, `requests`, `json`, `etl`

## 🎯 Goal

Fetch live data from any public API, transform it into a clean DataFrame, perform analysis, and create publication-ready visualizations — all running on Colab's cloud infrastructure.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A **public API endpoint** (REST/JSON) — examples:
  - CoinGecko (crypto): `https://api.coingecko.com/api/v3/...`
  - OpenWeather: `https://api.openweathermap.org/data/2.5/...`
  - JSONPlaceholder (demo): `https://jsonplaceholder.typicode.com/...`
  - Any API that returns JSON

## 📝 Prompt Template

```
Using Colab MCP, build a data pipeline notebook that:

**Data Source:** [API_ENDPOINT_URL]
**API Key (if needed):** [YOUR_API_KEY or "none"]

1. **Fetch & Parse**
   - Call the API with proper headers and error handling
   - Parse JSON response into a pandas DataFrame
   - Display raw data shape and sample rows

2. **Clean & Transform**
   - Handle missing values
   - Convert data types (dates, numbers)
   - Create derived columns if useful
   - Remove duplicates

3. **Analysis**
   - Summary statistics
   - Group-by aggregations on key dimensions
   - Time-based trends (if datetime data exists)
   - Top/bottom rankings

4. **Visualization** (seaborn + matplotlib)
   - Line chart for trends over time
   - Bar chart for category comparisons
   - Scatter plot for correlations
   - Summary dashboard with subplots

5. **Export**
   - Save cleaned data as CSV
   - Print data dictionary (column name, type, description)

Handle API pagination if the endpoint supports it.
Add retry logic with exponential backoff for reliability.
```

## 🔄 What the Agent Does

1. **Creates notebook** titled "API Pipeline: [source name]"
2. **Installs dependencies** — requests, pandas, matplotlib, seaborn, tenacity
3. **Builds fetch function** with error handling, retries, and pagination
4. **Parses JSON** — handles nested structures, flattens into DataFrame
5. **Cleans data** — type conversion, null handling, deduplication
6. **Generates analysis cells** — stats, groupby, trend detection
7. **Creates 4+ visualizations** — charts tailored to the data type
8. **Exports** cleaned CSV and prints data dictionary

## 💻 Example Output

### Cell 1: Fetch with Retry Logic

```python
import requests
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from time import sleep

sns.set_theme(style="darkgrid")

def fetch_with_retry(url, params=None, max_retries=3):
    """Fetch API data with exponential backoff."""
    for attempt in range(max_retries):
        try:
            response = requests.get(url, params=params, timeout=30)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            if attempt == max_retries - 1:
                raise
            wait = 2 ** attempt
            print(f"Retry {attempt + 1}/{max_retries} in {wait}s: {e}")
            sleep(wait)

# Fetch cryptocurrency market data
url = "https://api.coingecko.com/api/v3/coins/markets"
params = {
    "vs_currency": "usd",
    "order": "market_cap_desc",
    "per_page": 100,
    "page": 1,
    "sparkline": False
}

data = fetch_with_retry(url, params)
df = pd.DataFrame(data)
print(f"Fetched {len(df)} records with {len(df.columns)} columns")
df.head()
```

### Cell 2: Clean & Transform

```python
# Select and rename columns
columns_map = {
    'id': 'coin', 'symbol': 'ticker', 'name': 'name',
    'current_price': 'price_usd', 'market_cap': 'market_cap',
    'total_volume': 'volume_24h', 'price_change_percentage_24h': 'change_24h',
    'market_cap_rank': 'rank'
}
df = df[columns_map.keys()].rename(columns=columns_map)

# Type conversions
df['price_usd'] = pd.to_numeric(df['price_usd'], errors='coerce')
df['change_24h'] = pd.to_numeric(df['change_24h'], errors='coerce')

# Derived columns
df['volume_to_mcap'] = (df['volume_24h'] / df['market_cap'] * 100).round(2)
df['market_tier'] = pd.cut(df['rank'], bins=[0, 10, 50, 100],
                           labels=['Blue Chip', 'Mid Cap', 'Small Cap'])

print(f"Cleaned: {df.shape[0]} rows × {df.shape[1]} columns")
print(f"Missing values:\n{df.isnull().sum()[df.isnull().sum() > 0]}")
df.head(10)
```

### Cell 3: Multi-Panel Dashboard

```python
fig, axes = plt.subplots(2, 2, figsize=(16, 12))
fig.suptitle('Cryptocurrency Market Overview', fontsize=16, fontweight='bold')

# Top 15 by market cap
top15 = df.nlargest(15, 'market_cap')
axes[0,0].barh(top15['ticker'].str.upper(), top15['market_cap'] / 1e9)
axes[0,0].set_xlabel('Market Cap (Billion USD)')
axes[0,0].set_title('Top 15 by Market Cap')
axes[0,0].invert_yaxis()

# 24h price change distribution
colors = ['#e74c3c' if x < 0 else '#2ecc71' for x in df['change_24h'].dropna()]
axes[0,1].hist(df['change_24h'].dropna(), bins=25, color='steelblue', edgecolor='white')
axes[0,1].axvline(0, color='red', linestyle='--', alpha=0.7)
axes[0,1].set_xlabel('24h Change (%)')
axes[0,1].set_title('Price Change Distribution')

# Volume vs Market Cap
axes[1,0].scatter(df['market_cap'] / 1e9, df['volume_24h'] / 1e9,
                  alpha=0.6, c=df['change_24h'], cmap='RdYlGn', edgecolors='gray')
axes[1,0].set_xlabel('Market Cap (B)')
axes[1,0].set_ylabel('24h Volume (B)')
axes[1,0].set_title('Volume vs Market Cap')
axes[1,0].set_xscale('log')
axes[1,0].set_yscale('log')

# Market tier composition
tier_stats = df.groupby('market_tier')['market_cap'].sum() / 1e9
axes[1,1].pie(tier_stats, labels=tier_stats.index, autopct='%1.1f%%',
              colors=['#3498db', '#f39c12', '#95a5a6'])
axes[1,1].set_title('Market Cap by Tier')

plt.tight_layout()
plt.show()
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **API key auth** | `"Add Bearer token: [KEY] in Authorization header"` |
| **Paginated API** | `"Fetch all pages, API uses offset/limit pagination"` |
| **Multiple endpoints** | `"Also fetch from [URL2] and merge on [key]"` |
| **Real-time refresh** | `"Add a cell to re-fetch and compare with previous data"` |
| **Webhook trigger** | `"Save results to Google Sheets via gspread"` |

## 🔗 Related Recipes

- [CSV → Insights Report](csv-to-insights.md) — deep-dive the fetched data
- [Scheduled Scraper](../automation/scheduled-scraper.md) — automate recurring data pulls
- [Report Generator](../automation/report-generator.md) — auto-format results

---

← [Back to Catalog](../../README.md#-recipe-catalog)
