# Support Vector Regression (SVR)

Predicting salary from position level with an RBF-kernel support vector regressor.

| Notebook | Dataset | Goal |
|---|---|---|
| [support_vector_regression.ipynb](support_vector_regression.ipynb) | `Position_Salaries.csv` (10 rows) | Predict the salary for position level 6.5 |

## What the notebook does

1. Loads position level (1 to 10) and salary.
2. Scales both X and y with `StandardScaler`. SVR has no built-in feature scaling, so this step matters.
3. Fits `SVR(kernel='rbf')`.
4. Predicts the salary for level 6.5 and converts it back to dollars with the y scaler.
5. Plots the fitted curve, plus a smooth version on a 0.1-step grid.

## Results

| Model | Prediction for level 6.5 |
|---|---|
| SVR (RBF kernel) | $170,370 |

The curve fits levels 1 to 9 closely. It treats the CEO salary ($1M) as an outlier, so it doesn't bend up to reach that point.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
