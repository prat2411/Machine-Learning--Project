# Polynomial Regression

Predicting salary from position level when the relationship isn't a straight line, and comparing a linear fit with a degree-4 polynomial fit.

| Notebook | Dataset | Goal |
|---|---|---|
| [polynomial_regression.ipynb](polynomial_regression.ipynb) | `Position_Salaries.csv` (10 rows) | Check whether a candidate claiming a past salary of about $160k at level 6.5 is telling the truth |

## What the notebook does

1. Loads position level (1 to 10) and salary.
2. Fits a plain `LinearRegression` as a baseline.
3. Builds degree-4 features with `PolynomialFeatures` and fits a second linear model on them.
4. Plots both fits, plus a smooth curve on a 0.1-step grid.
5. Predicts the salary for level 6.5 with each model.

## Results

| Model | Prediction for level 6.5 |
|---|---|
| Linear regression | $330,379 |
| Polynomial regression (degree 4) | $158,862 |

The straight line badly overshoots because salaries grow sharply at senior levels. The polynomial model follows the curve and gives a prediction that's close to the candidate's claim of about $160k.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
