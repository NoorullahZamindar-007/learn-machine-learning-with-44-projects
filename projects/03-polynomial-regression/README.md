# 03 — Polynomial Regression: Nonlinear Salary Prediction

**Project 03 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/03-polynomial-regression/03_polynomial_regression.ipynb)

## Problem
Predict an employee's annual salary from age, years of experience, education level,
gender and job title — and test honestly whether a curved (polynomial) relationship
beats the straight line from Projects 01–02.

## Dataset
[Salary Prediction (rkiattisak) on Kaggle](https://www.kaggle.com/datasets/rkiattisak/salaly-prediction-for-beginer),
license CC BY 4.0. The dataset page states the data was LLM-generated for educational
use. 375 raw rows → 323 clean rows after dropping empty rows, exact duplicates
(leakage guard) and one impossible $350 salary.

## Approach
- EDA: distributions, correlations (Age vs Experience ≈ 0.98), education/gender bands.
- Feature engineering: 174 job titles → 7 seniority/role keyword flags.
- From-scratch polynomial regression (Vandermonde + normal equation) verified against
  scikit-learn.
- Leakage-free pipeline: title flags → polynomial expansion → scaling → education
  ordinal encoding → gender one-hot → Ridge.
- 12 candidate models compared by 5-fold CV on the training set; test set used once.

## Results (real run, seed 42)
- Best polynomial model: **degree 2 + Ridge(alpha=10)** — CV R² 0.9464, CV RMSE $11,177.
- Held-out test (65 rows): **R² 0.9307, RMSE $11,641.20, MAE $8,940.81, MAPE 9.78%**.
- Honest note: the plain linear baseline was marginally better in CV (R² 0.9478) —
  on this synthetic data the relationship is almost linear once seniority and education
  are included. Unregularised degree-2 overfit badly (CV R² 0.9231); Ridge fixed it.

## How to run
Open the notebook in Colab (badge above) or on Kaggle with the dataset attached, then
**Run all**. Locally, place `Salary Data.csv` next to the notebook or let it download
the public Kaggle copy automatically.

## Key lessons
Scale after polynomial expansion, regularise when coefficients multiply, deduplicate
before splitting, and let a comparison table — not assumption — choose the degree.
