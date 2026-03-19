# Recipe: Causal Inference Analysis

> **Difficulty:** 🔴 Advanced · **Time:** ~15 min · **Tags:** `causal`, `dowhy`, `statistics`, `treatment-effect`
> **Colab Advantage:** 📦 scipy/statsmodels ready for causal modeling

## 🎯 Goal
Go beyond correlation to **causation** — estimate treatment effects from observational data using modern causal inference methods.

## 📝 Prompt Template
```
Using Colab MCP, create a causal inference notebook.
**Data:** [CSV_URL or "generate data with treatment/outcome/confounders"]
1. Setup: Install dowhy, econml. Load observational data.
2. Causal DAG: Draw the causal graph (treatment → outcome, confounders)
3. Identification: Backdoor/frontdoor criteria, instrumental variables
4. Estimation: Propensity Score Matching, IPW, Doubly Robust
5. Robustness: Refutation tests (placebo, random common cause, subset)
6. Heterogeneous Effects: CATE estimation (who benefits most?)
7. Report: ATE, confidence interval, sensitivity analysis
```

## 💻 Key Output
```python
import dowhy
model = dowhy.CausalModel(data=df, treatment='discount', outcome='purchase',
    common_causes=['age', 'income', 'loyalty_score'])
estimate = model.identify_effect().estimate_effect(method_name="backdoor.propensity_score_matching")
# ATE: 0.12 (12% increase in purchase probability from discount)
# Refutation passed: random common cause p=0.78 (robust ✅)
```

## 🔗 Related: [A/B Test Analysis](ab-test-analysis.md) · [Anomaly Detection](anomaly-detection.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
