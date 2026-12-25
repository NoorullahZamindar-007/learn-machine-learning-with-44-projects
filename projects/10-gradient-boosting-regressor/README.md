# 10 — Gradient Boosting Regressor: Learning From Your Own Mistakes

**Project 10 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

Predict house prices with **gradient boosting** — shallow decision trees grown
one after another, each trained on the residuals (the mistakes) of the model so
far, with shrinkage controlling how fast it learns.

## Dataset
[Housing Prices Regression](https://www.kaggle.com/datasets/denkuznetz/housing-prices-regression)
(denkuznetz on Kaggle, Apache 2.0). 500 properties, 10 numeric features
(size, bedrooms, bathrooms, floors, year built, garden, pool, garage, location
score, distance to centre), target `Price`. Loaded at runtime, never committed.

## What's inside
- Boosting vs bagging intuition + mathematics (additive model, negative
  gradient = residuals for squared loss, shrinkage, depth = interaction order)
- Gradient boosting implemented **from scratch** (validation R² 0.9269 vs
  scikit-learn 0.9219 at the same settings)
- Staged-prediction curves: how learning rate delays/softens overfitting
- Randomised tuning (40 candidates, train CV only); raw vs engineered features
- Impurity + permutation importance, partial dependence
- **Best-accuracy contest**: 18 candidates (mean, Ridge, Lasso, ElasticNet,
  Ridge+poly2, KNN, SVR, decision tree, Random Forest + tuned, ExtraTrees,
  Gradient Boosting default + tuned, HistGradientBoosting + tuned, AdaBoost,
  voting, stacking; XGBoost/LightGBM join automatically on Kaggle/Colab)
  compared by identical 5-fold CV on the training set; test set touched once

## Results (real run, seed 42, 80/20 split)
Plainly stated: the price signal in this dataset is close to **linear**, so a
regularised linear model honestly beats every tree ensemble. Gradient boosting
is still the strongest tree method here and is taught in depth.

| Model | CV R² | Test R² | Test RMSE | Test MAE | MAPE |
|---|---:|---:|---:|---:|---:|
| **Lasso (scaled, alpha=100) — winner** | **0.9741** | **0.9697** | $21,359.96 | $16,914.13 | 3.42% |
| Stacking (GB+HGB+RF+ET) | 0.9589 | — | — | — | — |
| Gradient Boosting tuned (900 trees, lr 0.0549, depth 2, subsample 0.84) | 0.9587 | 0.9462 | $28,453.28 | $22,524.73 | 4.56% |
| HistGradientBoosting tuned | 0.9407 | — | — | — | — |
| Gradient Boosting default | 0.9296 | — | — | — | — |
| Random Forest tuned | 0.8705 | — | — | — | — |

Lesson: boosting is powerful, but it cannot beat the structure of the data.
When the truth is nearly linear, the simplest honest model wins — which is
exactly why every project in this series runs the full contest.

## Run it
Open `10_gradient_boosting_regressor.ipynb` in
[Google Colab](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/10-gradient-boosting-regressor/10_gradient_boosting_regressor.ipynb)
and choose **Runtime → Run all**. The notebook loads the dataset automatically
(Kaggle input search, local copy, or kagglehub). Full run takes roughly
8–10 minutes on a 4-core CPU (the tuning searches dominate).
