# Recipe: Model Comparison

> **Difficulty:** 🟡 Intermediate · **Time:** ~15 min · **Category:** ML Training
> **Tags:** `comparison`, `benchmark`, `sklearn`, `metrics`, `visualization`

## 🎯 Goal

Train **3+ models** on the same dataset, evaluate them head-to-head with multiple metrics, and produce a clear winner report — with statistical significance testing and visual comparisons.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A dataset (CSV URL or built-in dataset name)
- GPU runtime recommended for deep learning models

## 📝 Prompt Template

```
Using Colab MCP, create a model comparison notebook.

**Dataset:** [DATASET_NAME or CSV_URL]
**Task:** [classification | regression]
**Models to compare:** [LIST_MODELS or "auto-select 5 diverse models"]

1. **Setup & Data**
   - Load and split data (stratified 70/15/15)
   - Standardize features where needed
   - Show dataset statistics

2. **Models** (train each with cross-validation)
   - Logistic Regression (baseline)
   - Random Forest
   - XGBoost
   - LightGBM
   - Neural Network (simple MLP)
   - (Add more if relevant)

3. **Evaluation**
   - 5-fold cross-validation scores for each model
   - Test set: accuracy, precision, recall, F1, AUC-ROC
   - Training time comparison
   - Confusion matrices side-by-side

4. **Visual Comparison**
   - Bar chart: all metrics for all models
   - ROC curves overlaid on same plot
   - Box plot: CV score distributions
   - Radar chart: multi-metric comparison
   - Training time vs performance scatter

5. **Statistical Testing**
   - Paired t-test between top 2 models
   - Is the difference statistically significant?

6. **Recommendation**
   - Summary table ranked by primary metric
   - Winner declaration with reasoning
   - Trade-off analysis (speed vs accuracy)
```

## 🔄 What the Agent Does

1. **Creates notebook** with title "Model Comparison: [dataset]"
2. **Loads and preprocesses** the dataset with proper splits
3. **Trains 5+ models** — each with 5-fold cross-validation
4. **Evaluates** every model on every metric
5. **Generates comparison charts** — ROC curves, bar charts, radar plots
6. **Runs statistical tests** to determine significance
7. **Writes recommendation** based on results

## 💻 Example Output

### Cell 1: Model Training Loop

```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from xgboost import XGBClassifier
from lightgbm import LGBMClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.model_selection import cross_val_score
import time

models = {
    'Logistic Regression': LogisticRegression(max_iter=1000),
    'Random Forest': RandomForestClassifier(n_estimators=200),
    'XGBoost': XGBClassifier(n_estimators=200, use_label_encoder=False, eval_metric='logloss'),
    'LightGBM': LGBMClassifier(n_estimators=200, verbose=-1),
    'MLP Neural Net': MLPClassifier(hidden_layer_sizes=(128, 64), max_iter=500),
}

results = {}
for name, model in models.items():
    start = time.time()
    cv_scores = cross_val_score(model, X_train, y_train, cv=5, scoring='f1_weighted')
    model.fit(X_train, y_train)
    train_time = time.time() - start

    y_pred = model.predict(X_test)
    results[name] = {
        'cv_mean': cv_scores.mean(),
        'cv_std': cv_scores.std(),
        'cv_scores': cv_scores,
        'test_f1': f1_score(y_test, y_pred, average='weighted'),
        'test_accuracy': accuracy_score(y_test, y_pred),
        'train_time': train_time,
        'model': model
    }
    print(f"{name:25s} | CV: {cv_scores.mean():.4f} ± {cv_scores.std():.4f} | "
          f"Test F1: {results[name]['test_f1']:.4f} | Time: {train_time:.1f}s")
```

**Output:**
```
Logistic Regression       | CV: 0.8934 ± 0.0121 | Test F1: 0.8891 | Time: 0.3s
Random Forest             | CV: 0.9312 ± 0.0089 | Test F1: 0.9287 | Time: 2.1s
XGBoost                   | CV: 0.9456 ± 0.0067 | Test F1: 0.9423 | Time: 1.8s
LightGBM                  | CV: 0.9478 ± 0.0071 | Test F1: 0.9451 | Time: 0.9s
MLP Neural Net            | CV: 0.9201 ± 0.0134 | Test F1: 0.9178 | Time: 12.4s
```

### Cell 2: ROC Curves Overlay

```python
from sklearn.metrics import roc_curve, auc

fig, ax = plt.subplots(figsize=(10, 8))
colors = ['#e74c3c', '#3498db', '#2ecc71', '#f39c12', '#9b59b6']

for (name, res), color in zip(results.items(), colors):
    if hasattr(res['model'], 'predict_proba'):
        y_prob = res['model'].predict_proba(X_test)[:, 1]
        fpr, tpr, _ = roc_curve(y_test, y_prob)
        roc_auc = auc(fpr, tpr)
        ax.plot(fpr, tpr, color=color, lw=2,
                label=f"{name} (AUC={roc_auc:.3f})")

ax.plot([0, 1], [0, 1], 'k--', alpha=0.3)
ax.set_xlabel('False Positive Rate', fontsize=12)
ax.set_ylabel('True Positive Rate', fontsize=12)
ax.set_title('ROC Curves — Model Comparison', fontsize=14, fontweight='bold')
ax.legend(loc='lower right', fontsize=11)
plt.tight_layout()
plt.show()
```

### Cell 3: Winner Summary

```python
summary = pd.DataFrame({
    name: {
        'CV F1 (mean)': f"{r['cv_mean']:.4f}",
        'CV F1 (std)': f"±{r['cv_std']:.4f}",
        'Test F1': f"{r['test_f1']:.4f}",
        'Test Accuracy': f"{r['test_accuracy']:.4f}",
        'Train Time': f"{r['train_time']:.1f}s",
    }
    for name, r in results.items()
}).T.sort_values('Test F1', ascending=False)

print("🏆 RANKING (by Test F1):")
print(summary.to_string())
```

**Output:**
```
🏆 RANKING (by Test F1):
                       CV F1 (mean)  CV F1 (std)  Test F1  Test Accuracy  Train Time
LightGBM               0.9478       ±0.0071      0.9451   0.9440         0.9s
XGBoost                 0.9456       ±0.0067      0.9423   0.9410         1.8s
Random Forest           0.9312       ±0.0089      0.9287   0.9280         2.1s
MLP Neural Net          0.9201       ±0.0134      0.9178   0.9160         12.4s
Logistic Regression     0.8934       ±0.0121      0.8891   0.8870         0.3s
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Deep learning** | `"Include ResNet and BERT in the comparison"` |
| **Regression** | `"Use MSE, MAE, R² instead of classification metrics"` |
| **Feature importance** | `"Show feature importance plots for tree-based models"` |
| **Ensemble** | `"Create a stacking ensemble from top 3 models"` |
| **AutoML** | `"Also run AutoSklearn or FLAML as baselines"` |

## 🔗 Related Recipes

- [Quick Fine-tune](quick-finetune.md) — deep-dive the winning model
- [Hyperparameter Sweep](hyperparameter-sweep.md) — optimize the winner's params
- [Experiment Journal](../research/experiment-journal.md) — log comparison results

---

← [Back to Catalog](../../README.md#-recipe-catalog)
