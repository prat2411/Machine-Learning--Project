# Random Forest Regression

Predicting salary from position level with an ensemble of 10 decision trees.

| Notebook | Dataset | Goal |
|---|---|---|
| [random_forest_regression.ipynb](random_forest_regression.ipynb) | `Position_Salaries.csv` (10 rows) | Predict the salary for position level 6.5 |

## What the notebook does

1. Loads position level (1 to 10) and salary.
2. Fits `RandomForestRegressor(n_estimators=10, random_state=0)`.
3. Predicts the salary for level 6.5.
4. Plots the prediction on a fine 0.01-step grid.

## Results

| Model | Prediction for level 6.5 |
|---|---|
| Random forest (10 trees) | $167,000 |

Each tree is trained on a random sample of the data, and the forest averages their answers. This gives finer steps than a single tree, and a prediction close to the candidate's claim of about $160k.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
