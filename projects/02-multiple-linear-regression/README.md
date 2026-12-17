# 02 — Multiple Linear Regression: California House-Price Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/02-multiple-linear-regression/02_multiple_linear_regression.ipynb)

Project 02 of [Learn Machine Learning Through 44 Practical Projects](../../README.md). The notebook predicts the median house value of a California district from several features at once — location, housing age, rooms, bedrooms, population, households, income, and ocean proximity. It walks through the whole workflow: the intuition and mathematics of multiple linear regression, exploratory data analysis with charts and interpretation, leakage-safe preprocessing, a baseline, several model variants compared in one table, error analysis, and a worked prediction example. Every section has a written explanation and the code is commented throughout, so you can follow what each part does and why.

## Dataset

California Housing Prices, originally from the 1990 U.S. Census (Pace & Barry, 1997), via Kaggle: https://www.kaggle.com/datasets/camnugent/california-housing-prices. The dataset itself is not committed to this repository — the notebook loads it from the source, and the Kaggle version has it attached as an input.

## Best model and results

The notebook compares multiple variants and keeps only the best honest result. The winner is Ridge regression (alpha = 1000) on engineered ratio features with polynomial terms, evaluated on a held-out test set:

| Metric | Test value |
|---|---:|
| R² | 0.6780 |
| RMSE | $64,953.91 |
| MAE | $46,381.98 |

These numbers come from a real executed run of the notebook, not from estimates. A linear model has a natural ceiling on this dataset because house prices don't move in straight lines with location and income, and the notebook's error analysis shows exactly where that ceiling bites.

## How to run it

- **Google Colab:** click the badge above, then choose **Runtime → Run all**. No local setup needed.
- **Kaggle:** the notebook is also published on Kaggle with the California Housing dataset attached, so you can copy and edit it there and run everything in the Kaggle runtime.
- **Locally:** install `jupyter numpy pandas matplotlib seaborn scikit-learn`, open `02_multiple_linear_regression.ipynb`, and run it top to bottom.

Random seeds are set, so your results should match the table above.
