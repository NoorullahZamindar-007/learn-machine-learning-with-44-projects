# 09 — Random Forest Regressor: Ensemble California House-Price Prediction

**Project 09 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

Predict the median house value of a California census block group with a
**Random Forest** — hundreds of deep decision trees, each trained on a bootstrap
sample with random feature subsets, averaged into one low-variance prediction.

## Dataset
[California Housing Prices](https://www.kaggle.com/datasets/camnugent/california-housing-prices)
(camnugent on Kaggle; original source Pace & Barry, 1997, via StatLib — public
census-derived data, loaded at runtime and never committed). 20,640 block groups,
8 numeric features + `ocean_proximity`, target `median_house_value` (capped at
500,001 on 965 rows; `total_bedrooms` missing on 207 rows).

## What's inside
- Random Forest intuition + mathematics (bagging, feature randomness,
  Var = ρσ² + (1−ρ)/B·σ², out-of-bag error), when to use / not use
- A random forest implemented **from scratch** (manual bootstrap + random
  feature subsets + averaging + OOB estimate) vs scikit-learn's
- OOB error vs number of trees; `max_features` / `min_samples_leaf` /
  `max_depth` sweep; raw vs engineered features (ratios, metro distances, logs)
- Impurity + permutation feature importances (with caveats); prediction
  intervals from individual tree predictions, with measured coverage
- **Best-accuracy contest**: 15 candidates (mean baseline, Ridge raw,
  Ridge engineered+geo+polynomial, tuned KNN, SVR, tuned decision tree,
  RF default, RF tuned, ExtraTrees, GradientBoosting, HistGradientBoosting
  default + tuned, AdaBoost, voting, stacking; XGBoost/LightGBM join
  automatically on runtimes that provide them, e.g. Kaggle) compared by
  5-fold CV on the training set; test set touched once

## Results (real run, seed 42, 80/20 split)
Plainly stated: the tuned forest is **not** the best single model here — tuned
HistGradientBoosting edges it in CV — and stacking the leaders wins the local contest. On Kaggle/Colab, where LightGBM/XGBoost are installed, **LightGBM wins overall** (CV R² 0.8598, test R² **0.8643**, RMSE $42,173.66, MAE $26,871.30, MAPE 15.21%; verified 24 Dec 2026, Kaggle runtime 15m 7s, Colab Run-all clean).

| Model | CV R² | Test R² | Test RMSE | Test MAE | MAPE |
|---|---:|---:|---:|---:|---:|
| **Stacking (RF tuned + ExtraTrees + HistGB tuned + GradientBoosting + Ridge-geo, Ridge meta) — winner** | 0.8550 | **0.8570** | $43,286.02 | $27,838.93 | 15.55% |
| Random Forest tuned (300 trees, max_features=0.3, max_depth=28, min_samples_leaf=1, min_samples_split=5) | 0.8438 | 0.8444 | $45,153.28 | $28,755.63 | 16.06% |
| HistGradientBoosting tuned (best single model) | 0.8465 | — | — | — | — |
| Random Forest default (100 trees) | 0.8316 | — | — | — | — |
| Ridge engineered+geo+poly (Project 04 best) | 0.8174 | — | — | — | — |

From-scratch forest (60 trees): validation R² 0.8407, OOB R² 0.8428
(scikit-learn 60-tree forest validation R² 0.8345). OOB curve (max_features=0.6):
R² 0.8421 at 300 trees. Tuned forest 80% tree-spread prediction interval:
84.2% empirical coverage on the test set, mean width $97,745.

Lesson: decorrelation plus averaging is a reliable accuracy upgrade — the tuned
forest beats the single tree (CV R² 0.7546), the default forest and the Ridge
champion by a wide margin — and stacking applies the same idea one level up.

## Run it
Open `09_random_forest_regressor.ipynb` in
[Google Colab](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/09-random-forest-regressor/09_random_forest_regressor.ipynb)
and choose **Runtime → Run all**. The notebook loads the dataset automatically
(Kaggle input, local copy, or the public Hands-On ML mirror). Full run takes
roughly 15–20 minutes on a 4-core CPU (the 15-candidate contest dominates).
