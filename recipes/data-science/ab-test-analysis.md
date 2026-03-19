# Recipe: A/B Test Statistical Analysis

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `statistics`, `ab-test`, `hypothesis`, `scipy`
> **Colab Advantage:** 📦 scipy + statsmodels pre-installed for statistical testing

## 🎯 Goal
Analyze **A/B test results** with proper statistical rigor — calculate significance, effect size, confidence intervals, and make data-driven decisions.

## 📝 Prompt Template
```
Using Colab MCP, create an A/B test analysis notebook.
**Data:** [CSV with group/metric columns or "generate sample conversion data"]
1. Data Exploration: Sample sizes, conversion rates, distributions per group
2. Statistical Tests: Chi-square, t-test, Mann-Whitney U (choose appropriate)
3. Results: p-value, confidence interval, effect size (Cohen's d)
4. Power Analysis: Was the sample size sufficient?
5. Visualization: Conversion funnel, distribution comparison, CI plot
6. Bayesian: Optional Bayesian A/B test (probability B > A)
7. Decision: Clear recommendation with confidence level
8. Sequential Testing: Handle peeking problem with sequential analysis
```

## 💻 Key Output
```python
from scipy import stats
stat, p_value = stats.chi2_contingency([[980, 1020], [950, 1050]])[:2]
# Control: 49.0% conversion | Variant: 47.5% conversion
# p-value: 0.042 | Significant at α=0.05 ✅
# Effect size: -1.5pp | CI: [-2.9pp, -0.1pp]
# Recommendation: Variant is WORSE. Do NOT ship. 🚫
```

## 🔗 Related: [Customer Segmentation](customer-segmentation.md) · [Time Series Forecasting](time-series-forecasting.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
