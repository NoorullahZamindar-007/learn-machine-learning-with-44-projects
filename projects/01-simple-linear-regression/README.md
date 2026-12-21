# 01 — Simple Linear Regression: Salary Prediction with PyTorch

**Project 01 of 44 · Learn Machine Learning Through 44 Practical Projects**
**Author:** Noorullah Zamindar

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NoorullahZamindar-007/learn-machine-learning-with-44-projects/blob/main/projects/01-simple-linear-regression/01_simple_linear_regression.ipynb)

## Overview
This is the project that started the series, and Noorullah built it himself.
The notebook predicts salary from a single feature, years of experience, but
it doesn't call a ready-made regression function: the line is learned with a
PyTorch `nn.Linear(1, 1)` model trained by gradient descent. That makes every
step visible — tensors, standardization, the forward pass, MSE loss,
backpropagation, and the weight and bias updates. The notebook then converts
the learned parameters back to a plain equation, evaluates the model, plots
the regression line and residuals, and saves and reloads a checkpoint to
verify the predictions still match.

## Dataset
[Salary Dataset](https://www.kaggle.com/datasets/abhishek14398/salary-dataset-simple-linear-regression)
by Abhishek (Kaggle) — 30 observations with `YearsExperience` and `Salary`.
Experience and salary correlate at 0.978, so a straight line is an honest
first model. The dataset file is not committed; the notebook downloads it
with `kagglehub`.

## Model and results
- **Model:** PyTorch `nn.Linear(1, 1)`, MSE loss, SGD with learning rate 0.05,
  500 epochs. Inputs and targets are standardized with training-set
  statistics only, so the test data never leaks into preprocessing.
- **Split:** 24 training and 6 test records (20% test, seed 42).
- **Training:** loss fell from 0.768260 to 0.033982; training R² 0.9645,
  MAE 4,221.05, RMSE 5,205.98.
- **Held-out test:** R² 0.9024, MAE 6,286.45, RMSE 7,059.04.
- **Learned equation:** `Salary = 9,423.81 × YearsExperience + 24,380.22` —
  each extra year of experience adds about 9,424 to the predicted salary.
  For 7.5 years, the model predicts 95,058.81, and the reloaded checkpoint
  gives exactly the same answer.
- **Honest caveat:** with only 6 test records, these scores would move
  noticeably under a different split. The notebook says this itself.

All numbers above come from the notebook's own saved outputs.

## Run it
Open `01_simple_linear_regression.ipynb` in Colab (badge above) and choose
**Run all**. The notebook installs `kagglehub`, downloads the dataset, and
walks through the full pipeline with explanations at each stage. Its final
section saves the checkpoint, predictions, and a project summary to Google
Drive, so that part expects Colab; the model training and evaluation run
anywhere PyTorch does.
