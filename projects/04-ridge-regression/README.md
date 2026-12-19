# 04 — Ridge Regression: Regularized California House-Price Prediction

**Project 04 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/04-ridge-regression/04_ridge_regression.ipynb)

## Problem
Predict the median house value of a California census block group — and show how
L2 regularization (Ridge) keeps a rich, correlated feature set stable where plain
OLS coefficients would explode.

## Dataset
[California Housing Prices (camnugent) on Kaggle](https://www.kaggle.com/datasets/camnugent/california-housing-prices),
originally Pace & Barry (1997) via StatLib; public census-derived data (check the
Kaggle page for its stated license before redistributing). 20,640 block groups;
`total_bedrooms` has 207 missing values (median-imputed inside the pipeline);
target capped at 500,001 for 965 rows — analysed honestly in the notebook.

## Approach
- EDA: distributions, the target cap, income relationship, price geography,
  multicollinearity (rooms/bedrooms/population/households correlate 0.85–0.93),
  ocean-proximity bands.
- Row-wise feature engineering (no leakage): per-household ratios, fixed outlier
  caps, log1p on skewed counts, distances to six metro centres, 0.1° geographic
  grid cells as a categorical.
- From-scratch Ridge (closed form with the alpha·I term) verified against
  scikit-learn; coefficient shrinkage path plotted.
- Leakage-free pipeline: median impute → scale → degree-2 polynomial → re-scale →
  Ridge, with one-hot encoding (rare categories grouped, unseen ignored).
- 12 candidate models compared by 5-fold CV on the training set; test set used once.

## Results (real run, seed 42)
- Plain Ridge on raw features ≈ OLS (CV R² 0.6478 vs 0.6477) — little variance to remove.
- Engineered features: CV R² 0.7044. Adding the geo grid: 0.7840. Degree-2 alone: 0.7717.
- Best model: **engineered + 0.1° geo grid + degree-2 polynomial + Ridge(alpha=10)**
  — CV R² 0.8174, CV RMSE $49,396, CV MAE $32,849.
- Held-out test (4,128 rows): **R² 0.7974, RMSE $51,523.92, MAE $34,253.15, MAPE 19.50%**.
- Largest errors are on capped/high-income block groups, where the 500,001 cap
  censors true values.

## How to run
Open the notebook in Colab (badge above) or on Kaggle with the dataset attached,
then **Run all**. The notebook searches `/kaggle/input` for `housing.csv`, falls
back to a local copy, then to the public mirror — no dataset file is committed.

## Key lessons
Scale before you penalize, tune alpha by cross-validation (never on the test set),
and remember Ridge shrinks coefficients without selecting features — that is
Lasso's job, next in Project 05.
