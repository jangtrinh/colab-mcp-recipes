# Recipe: Hyperparameter Sweep

> **Difficulty:** 🔴 Advanced · **Time:** ~20 min · **Category:** ML Training
> **Tags:** `hyperparameter`, `optuna`, `sweep`, `optimization`, `gpu`

## 🎯 Goal

Run an **automated hyperparameter search** (grid, random, or Bayesian) on Colab's GPU, visualize the optimization landscape, and identify the best configuration — without any manual trial-and-error.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A dataset and base model (or use one from [Quick Fine-tune](quick-finetune.md))
- GPU runtime recommended for faster sweeps

## 📝 Prompt Template

```
Using Colab MCP, create a hyperparameter sweep notebook with GPU runtime.

**Model:** [MODEL_NAME or "sklearn RandomForest"]
**Dataset:** [DATASET_NAME or CSV_URL]
**Task:** [classification | regression]

1. **Setup**
   - Install optuna, scikit-learn, matplotlib, plotly
   - Load and preprocess dataset
   - Define train/val/test splits

2. **Define Search Space**
   - Learning rate: log-uniform [1e-5, 1e-2]
   - Batch size: [8, 16, 32]
   - Number of layers/depth: [2, 4, 6, 8]
   - Dropout: uniform [0.0, 0.5]
   - Optimizer: [Adam, AdamW, SGD]
   - (adjust parameters to match the model type)

3. **Run Optuna Study**
   - 50 trials with TPE sampler (Bayesian)
   - Prune bad trials early with MedianPruner
   - Log each trial's score
   - Print best parameters when done

4. **Visualization**
   - Optimization history (score vs trial)
   - Parameter importance (which params matter most)
   - Parallel coordinate plot
   - Contour plots for top 2 parameters
   - Slice plots for each parameter

5. **Train Best Model**
   - Train with optimal hyperparameters
   - Full evaluation on test set
   - Compare with default hyperparameters

6. **Summary Table**
   - Top 10 trials ranked by score
   - Default vs best performance improvement
```

## 🔄 What the Agent Does

1. **Creates GPU notebook** with Optuna and ML libraries
2. **Defines objective function** with the full search space
3. **Runs 50 Bayesian optimization trials** with early pruning
4. **Generates 5+ interactive plots** showing the optimization landscape
5. **Trains final model** with best-found parameters
6. **Compares** default vs optimized performance

## 💻 Example Output

### Cell 1: Optuna Study

```python
import optuna
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import f1_score

def objective(trial):
    params = {
        'n_estimators': trial.suggest_int('n_estimators', 50, 500, step=50),
        'max_depth': trial.suggest_int('max_depth', 3, 20),
        'min_samples_split': trial.suggest_int('min_samples_split', 2, 20),
        'min_samples_leaf': trial.suggest_int('min_samples_leaf', 1, 10),
        'max_features': trial.suggest_categorical('max_features', ['sqrt', 'log2', None]),
        'criterion': trial.suggest_categorical('criterion', ['gini', 'entropy']),
    }

    model = RandomForestClassifier(**params, random_state=42, n_jobs=-1)
    model.fit(X_train, y_train)
    y_pred = model.predict(X_val)
    return f1_score(y_val, y_pred, average='weighted')

study = optuna.create_study(
    direction='maximize',
    sampler=optuna.samplers.TPESampler(seed=42),
    pruner=optuna.pruners.MedianPruner()
)
study.optimize(objective, n_trials=50, show_progress_bar=True)

print(f"\nBest F1 Score: {study.best_value:.4f}")
print(f"Best Parameters: {study.best_params}")
```

**Output:**
```
Best F1 Score: 0.9534
Best Parameters: {
    'n_estimators': 350,
    'max_depth': 12,
    'min_samples_split': 5,
    'min_samples_leaf': 2,
    'max_features': 'sqrt',
    'criterion': 'entropy'
}
```

### Cell 2: Parameter Importance

```python
from optuna.visualization import plot_param_importances, plot_optimization_history

fig = plot_param_importances(study)
fig.update_layout(title="Which Parameters Matter Most?", template="plotly_dark")
fig.show()
```

### Cell 3: Default vs Best Comparison

```python
# Default model
default_model = RandomForestClassifier(random_state=42)
default_model.fit(X_train, y_train)
default_f1 = f1_score(y_test, default_model.predict(X_test), average='weighted')

# Optimized model
best_model = RandomForestClassifier(**study.best_params, random_state=42)
best_model.fit(X_train, y_train)
best_f1 = f1_score(y_test, best_model.predict(X_test), average='weighted')

improvement = ((best_f1 - default_f1) / default_f1) * 100
print(f"Default F1:   {default_f1:.4f}")
print(f"Optimized F1: {best_f1:.4f}")
print(f"Improvement:  {improvement:+.1f}%")
```

**Output:**
```
Default F1:   0.9211
Optimized F1: 0.9534
Improvement:  +3.5%
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Deep learning** | `"Sweep lr, batch_size, dropout for a PyTorch model"` |
| **100+ trials** | `"Run 100 trials to better explore the space"` |
| **Custom metric** | `"Optimize for precision@0.9 recall threshold"` |
| **Distributed** | `"Use Optuna's RDB storage for multi-GPU parallel sweeps"` |
| **Resume sweep** | `"Save study to pickle and add option to resume"` |

## 🔗 Related Recipes

- [Quick Fine-tune](quick-finetune.md) — fine-tune once with fixed params
- [Model Comparison](model-comparison.md) — compare architectures, not just params
- [Experiment Journal](../research/experiment-journal.md) — track all your sweeps

---

← [Back to Catalog](../../README.md#-recipe-catalog)
