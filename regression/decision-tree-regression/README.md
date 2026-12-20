# Decision Tree Regression

Predicting salary from position level with a single decision tree.

| Notebook | Dataset | Goal |
|---|---|---|
| [decision_tree_regression.ipynb](decision_tree_regression.ipynb) | `Position_Salaries.csv` (10 rows) | Predict the salary for position level 6.5 |

## What the notebook does

1. Loads position level (1 to 10) and salary.
2. Fits `DecisionTreeRegressor(random_state=0)`. Trees split the data into ranges, so no feature scaling is needed.
3. Predicts the salary for level 6.5.
4. Plots the prediction on a fine 0.01-step grid to show the step shape.

## Results

| Model | Prediction for level 6.5 |
|---|---|
| Decision tree | $150,000 |

A tree predicts the same value for every input inside a leaf, so the plot looks like a staircase. With only one feature and 10 rows, it simply returns the salary of the nearest level (level 6). Trees become more useful with more features and more data.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
