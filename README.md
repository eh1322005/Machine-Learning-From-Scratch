# Linear Regression & Gradient Descent — from scratch

<p align="left">
  <img src="https://img.shields.io/badge/topic-linear%20regression-blue?style=flat-square" alt="Linear regression">
  <img src="https://img.shields.io/badge/topic-gradient%20descent-orange?style=flat-square" alt="Gradient descent">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-1.4%2B-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
</p>

Most material stops at `model.fit()`. This notebook builds the same models by hand — the loss, the gradient, the update rule — and then checks every from-scratch implementation against scikit-learn.

Everything lives in one executed notebook: **[`linear_regression_gradient_descent.ipynb`](linear_regression_gradient_descent.ipynb)**.

## What is inside

1. **Foundations** — supervised learning, problem types, the libraries involved.
2. **Linear regression, the theory** — assumptions, ordinary least squares, and the metrics: MSE, MAE, R², adjusted R², explained variance.
3. **Simple linear regression** — one variable, the whole workflow: split, fit, evaluate, predict a file, plot actual vs predicted, read `m` and `b` off the model.
4. **Multiple linear regression** — coefficients, evaluation, and a hiring-salary exercise.
5. **Categorical encoding** — dummy variables, the dummy-variable trap, `BinaryEncoder`, and `ColumnTransformer` in scikit-learn.
6. **Train/test split** — what it protects against, and why feature scaling matters.
7. **Gradient descent, from scratch** — batch gradient descent with early stopping and learning-rate decay, stochastic gradient descent, multi-feature gradient descent, the θ / cost-function notation, and an object-oriented `LinearRegressionScratch` class. Each one is compared with scikit-learn's `LinearRegression` or `SGDRegressor`.
8. **Saving and loading a model** — pickle and joblib.

Several sections end with an exercise: Canada per-capita income, hiring salaries, car prices, and gradient descent on `test_scores.csv` against scikit-learn.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook linear_regression_gradient_descent.ipynb
```

A few sections read small exercise CSVs (`homeprices.csv`, `hiring.csv`, `test_scores.csv`) that are not committed here; each section shows the columns it expects, so the cells run as soon as you drop those files next to the notebook.

## Author

**Eslam Hassan** — [GitHub](https://github.com/eslamhassan1322) · [LinkedIn](https://www.linkedin.com/in/eslam-hassan-b36a76375)
