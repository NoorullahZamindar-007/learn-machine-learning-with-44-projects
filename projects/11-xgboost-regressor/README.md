# 11 · XGBoost Regressor — Production-Style House-Price Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/11-xgboost-regressor/11_xgboost_regressor.ipynb)

Project 11 of 44 in *Learn Machine Learning with 44 Projects*.

## Problem
Predict house **price** (dataset units) from size, rooms, amenities and location flags, using the [Housing Prices dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) (yasserh, CC0, 545 houses) — the same data, train/test split and CV folds as Project 05 (Lasso) and Project 06 (Elastic Net), for an honest head-to-head.

## What the notebook covers
- XGBoost intuition and mathematics: additive trees, gradient + hessian, regularised objective, optimal leaf weights and split gain.
- Full EDA with interpretation, leakage-safe preprocessing pipelines, three feature sets (core / engineered / compact-log), raw vs log target.
- A **from-scratch XGBoost-style booster** (λ-regularised leaf weights) — test R² 0.6727.
- Early-stopping learning curve and `RandomizedSearchCV` tuning (40 configurations, CV only).
- **Best-accuracy contest**: 20 candidates — linear family (incl. the Project 05/06 winners), KNN, SVR, tree, random forest, extra trees, gradient boosting, HistGradientBoosting, AdaBoost, LightGBM, default vs tuned XGBoost, voting and stacking ensembles.
- Error analysis, gain + permutation importance, prediction example, save/reload with joblib, common mistakes, interview questions and exercises.

## Honest result
Tuned XGBoost alone (CV R² 0.6521, test R² 0.6342) does **not** beat the regularised Elastic Net from Project 06 (test R² 0.6589) on this small dataset — 545 rows is little data for hundreds of trees, and the price signal is largely additive. But their errors differ, so blending them wins:

| Model | CV R² | Test R² | Test RMSE | Test MAE | Test MAPE |
|---|---:|---:|---:|---:|---:|
| **Stacking ElasticNet + XGBoost → Ridge (winner)** | **0.6857** | **0.6693** | **1,292,973** | **962,849** | **20.63%** |
| Elastic Net (Project 06 winner) | 0.6737 | 0.6589 | 1,313,116 | 975,246 | 20.34% |
| XGBoost tuned (core features, raw target) | 0.6521 | 0.6342 | — | — | — |

Best tuned XGBoost parameters: 586 trees, learning rate 0.027, max depth 4, subsample 0.61, colsample_bytree 0.53, reg_lambda 3.21, reg_alpha 0.15, min_child_weight 2, gamma 0.13.

## Run it
Open `11_xgboost_regressor.ipynb` in Colab (badge above) or Kaggle and Run All. The loader searches `/kaggle/input` first, then a local `Housing.csv`, then downloads the public dataset — no hardcoded paths, no keys.
