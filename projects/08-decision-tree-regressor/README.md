# 08 — Decision Tree Regressor: Rule-Based House-Price Prediction

Project 08 of 44 in *Learn Machine Learning Through 44 Practical Projects*.

Predict house prices with a **Decision Tree Regressor** — a model that asks yes/no
questions about the features and predicts the mean price of each leaf.

## Dataset
[House Price Regression Dataset / Home Value Insights](https://www.kaggle.com/datasets/prokshitha/home-value-insights)
by Prokshitha on Kaggle (license: "Other" per the dataset page; loaded at runtime,
not committed). 1,000 houses, 7 numeric features, target `House_Price`.

## What's inside
- Tree intuition + mathematics (MSE impurity, variance reduction, leaf means, pruning)
- A decision tree implemented **from scratch** in NumPy
- Depth sweep (bias–variance), readable tree diagram, feature importances
- Grid-search tuning + cost-complexity pruning
- **Best-accuracy contest**: 20+ candidates (linear family, KNN, SVR, tuned tree,
  Random Forest, Extra Trees, Gradient Boosting, HistGradientBoosting, AdaBoost,
  voting, stacking) compared by 5-fold CV; test set touched once

## Results (real run, seed 42)
Price in this dataset is almost perfectly linear in the features
(`Square_Footage` r ≈ 0.99), so the honest winner is linear, not the tree:

| Model | CV R² | Test R² | Test RMSE | Test MAE | MAPE |
|---|---:|---:|---:|---:|---:|
| **Lasso (best)** | 0.9985 | **0.9984** | $10,082 | $8,191 | 1.67% |
| Decision Tree (tuned: depth 8, min leaf 5) | 0.9845 | 0.9870 | $28,993 | $23,066 | 4.89% |

Lesson: match the model to the structure of the data — a staircase cannot beat a
straight line when the truth is a straight line.

## Run it
Open `08_decision_tree_regressor.ipynb` in
[Google Colab](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/08-decision-tree-regressor/08_decision_tree_regressor.ipynb)
and choose **Runtime → Run all**. The notebook loads the dataset automatically
(Kaggle input, local copy, or Kaggle's public download endpoint).
