# Naive Bayes

Predicting whether a social network user buys a product after seeing an ad, with a Gaussian naive Bayes classifier.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [naive_bayes.ipynb](naive_bayes.ipynb) | `Social_Network_Ads.csv` (400 rows) | Classify users as buyers (1) or non-buyers (0) from age and salary | 90% |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label.
2. Splits the data 75/25 into train and test sets and scales the features with `StandardScaler`.
3. Fits `GaussianNB()`, which applies Bayes' theorem and assumes each feature follows a normal distribution within each class.
4. Predicts one new user (age 30, salary $87,000) and then the whole test set.
5. Prints the confusion matrix and accuracy.
6. Plots the decision boundary on the training set and the test set.

## Results

Confusion matrix on the 100 test users:

|  | Predicted no | Predicted yes |
|---|---|---|
| **Actual no** | 65 | 3 |
| **Actual yes** | 7 | 25 |

That's an accuracy of **90%**. Naive Bayes is fast and simple, and it draws a smooth curved boundary.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

> The decision boundary plots take a few minutes to draw because they predict every point on a fine grid.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
