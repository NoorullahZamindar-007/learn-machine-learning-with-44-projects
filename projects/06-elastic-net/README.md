# 06 — Elastic Net: Combined L1 and L2 Regularization for House Prices

**Project 06 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/06-elastic-net/06_elastic_net.ipynb)

## Overview
Elastic Net mixes Lasso (L1) feature selection with Ridge (L2) shrinkage
stability, so correlated features are shrunk together (the grouping effect)
instead of one twin winning and the rest being dropped. The notebook implements
Elastic Net from scratch (coordinate descent), verifies it against scikit-learn,
demonstrates the grouping effect against Lasso and Ridge, tunes
`alpha` × `l1_ratio` by cross-validation, and compares 14 candidate models.

## Dataset
[Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
by M Yasser H (Kaggle, **CC0: Public Domain**) — the same 545 houses as Project 05,
so the Lasso head-to-head uses identical data, split and folds. Target `price` in
dataset units. The dataset file is not committed; the notebook loads it from
Kaggle input, a local copy, or Kaggle's public download endpoint.

## Best model and results
- **Model:** Elastic Net on `log1p(price)`, `alpha=0.0001`, `l1_ratio=0.1`,
  compact log features (`log_area`, `area_per_room`, bathrooms, stories, parking)
  + one-hot amenities.
- **Cross-validation (train):** R² 0.6737, RMSE 983,839, MAE 698,580
  (Project 05 Lasso: CV R² 0.6730).
- **Held-out test:** R² 0.6589, RMSE 1,313,116, MAE 975,246, MAPE 20.34%
  (Project 05 Lasso on the same test set: R² 0.6569, MAPE 20.41%).
- **Trade-off:** Elastic Net kept all 20 features with shrunk coefficients;
  Lasso kept a sparse 13 — a small accuracy gain bought with a denser model.

## Run it
Open `06_elastic_net.ipynb` in Colab (badge above) or Kaggle and choose
**Run all**. Everything is self-contained: EDA, preprocessing, from-scratch
implementation, grouping effect, tuning, evaluation, error analysis,
save/reload and prediction.
