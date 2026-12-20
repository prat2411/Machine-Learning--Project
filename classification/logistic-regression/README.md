# Logistic Regression

Predicting whether a social network user buys a product after seeing an ad, based on their age and estimated salary.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [logistic_regression.ipynb](logistic_regression.ipynb) | `Social_Network_Ads.csv` (400 rows) | Classify users as buyers (1) or non-buyers (0) | 89% |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label.
2. Splits the data 75/25 into train and test sets and scales the features with `StandardScaler`.
3. Fits `LogisticRegression(random_state=0)`.
4. Predicts one new user (age 30, salary $87,000) and then the whole test set.
5. Prints the confusion matrix and accuracy.
6. Plots the decision boundary on the training set and the test set.

## Results

Confusion matrix on the 100 test users:

|  | Predicted no | Predicted yes |
|---|---|---|
| **Actual no** | 65 | 3 |
| **Actual yes** | 8 | 24 |

That's an accuracy of **89%**. Logistic regression draws a straight-line boundary, so it misses some buyers in the curved region where older users with lower salaries also buy.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
