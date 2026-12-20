# 05 — Lasso Regression: House-Price Prediction with Feature Selection

**Project 05 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/05-lasso-regression/05_lasso_regression.ipynb)

## Overview
Lasso (L1) regression predicts house prices while automatically **selecting
features**: weak coefficients are pushed to exactly zero. The notebook implements
Lasso from scratch (coordinate descent with soft-thresholding), verifies it against
scikit-learn, reads the regularization path, and compares 12 candidate models by
cross-validation.

## Dataset
[Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
by M Yasser H (Kaggle, **CC0: Public Domain**) — 545 houses, 12 features
(area, bedrooms, bathrooms, stories, parking, six yes/no amenities, furnishing
status), target `price` in dataset units. The dataset file is not committed;
the notebook loads it from Kaggle input, a local copy, or Kaggle's public
download endpoint.

## Best model and results
- **Model:** Lasso on `log1p(price)`, `alpha=0.0005`, compact log features
  (`log_area`, `area_per_room`, bathrooms, stories, parking) + one-hot amenities.
- **Cross-validation (train):** R² 0.6730, RMSE 984,984, MAE 698,043.
- **Held-out test:** R² 0.6569, RMSE 1,316,848, MAE 978,101, MAPE 20.41%.
- **Feature selection:** 13 of 20 design-matrix features kept; 7 switched off.

## Run it
Open `05_lasso_regression.ipynb` in Colab (badge above) or Kaggle and choose
**Run all**. Everything is self-contained: EDA, preprocessing, from-scratch
implementation, tuning, evaluation, error analysis, save/reload and prediction.
