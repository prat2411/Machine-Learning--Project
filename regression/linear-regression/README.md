# Linear Regression

Predicting a continuous value with a straight-line model, in two notebooks:

| Notebook | Dataset | Goal | Test R² |
|---|---|---|---|
| [simple_linear_regression.ipynb](simple_linear_regression.ipynb) | `Salary_Data.csv` (30 rows) | Predict salary from years of experience | 0.97 |
| [multiple_linear_regression.ipynb](multiple_linear_regression.ipynb) | `50_Startups.csv` (50 rows) | Predict a startup's profit from R&D, administration and marketing spend, and state | 0.93 |

## What each notebook does

**Simple linear regression**
1. Loads the data and splits it 2/3 train, 1/3 test.
2. Fits `LinearRegression` from scikit-learn.
3. Plots the fitted line against the training set and the test set.

The fitted model is roughly `Salary ≈ 26,816 + 9,346 × YearsExperience`.

**Multiple linear regression**
1. Loads the data and one-hot encodes the `State` column.
2. Splits it 80/20 into train and test sets.
3. Fits `LinearRegression` and prints predicted vs. actual profit for the test set.

## Run it

Open a notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The datasets come from the course.
