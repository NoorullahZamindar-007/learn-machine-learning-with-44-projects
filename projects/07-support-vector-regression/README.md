# 07 — Support Vector Regression: Wine-Quality Prediction

**Project 07 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/07-support-vector-regression/07_support_vector_regression.ipynb)

## Overview
SVR taught properly — epsilon-insensitive tube, support vectors, `C`/`epsilon`/
`gamma`, kernels, a from-scratch linear SVR by subgradient descent, and grid
tuning — then, under this series' best-accuracy law, benchmarked honestly
against different algorithms and different ways: Ridge/Lasso/Elastic Net/Huber,
KNN, Decision Tree, Random Forest, Extra Trees, Gradient Boosting,
HistGradientBoosting, AdaBoost, ordinal expected-value classifiers, weighted
voting and stacking, all on engineered ratio/interaction/log features with
leakage-safe pipelines and 5-fold cross-validation.

## Dataset
[Wine Quality Dataset](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset)
by M Yasser H (Kaggle, **CC0: Public Domain**; originally UCI Wine Quality,
Cortez et al. 2009) — 1,143 red wines, 11 physicochemical features, quality
score 3–8. The dataset file is not committed; the notebook loads it from
Kaggle input, a local copy, or Kaggle's public download endpoint.

## Best model and results
- **Tuned SVR (RBF, C=0.8, epsilon=0.05, gamma=0.05):** CV R² 0.3906;
  held-out test R² 0.4339, RMSE 0.6043, MAE 0.4312, 91.7% within 1 point.
- **Honest verdict:** other algorithms beat SVR on this data. Tree ensembles
  carve the threshold effects in tabular chemistry data more sharply than
  SVR's smooth tube.
- **Winner (chosen by CV): weighted voting ensemble** — tuned Extra Trees,
  tuned Random Forest, Extra Trees classifier expected value, tuned KNN and
  tuned SVR (weights 3:2:3:1:1).
  - **Cross-validation (train):** R² 0.4839.
  - **Held-out test:** R² 0.4786, RMSE 0.5800, MAE 0.4034,
    91.7% within 1 quality point, 68.1% exactly right after rounding.
- Full comparison table (9 finalists, CV + test) is in the notebook.

## Run it
Open `07_support_vector_regression.ipynb` in Colab (badge above) or Kaggle and
choose **Run all**. Everything is self-contained: EDA, feature engineering,
from-scratch SVR, kernel comparison, tuning, the full algorithm contest,
ensembles, error analysis, permutation importance, save/reload and prediction.
