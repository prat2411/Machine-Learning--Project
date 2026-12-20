# Decision Tree Classification

Predicting whether a social network user buys a product after seeing an ad, with a decision tree.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [decision_tree_classification.ipynb](decision_tree_classification.ipynb) | `Social_Network_Ads.csv` (400 rows) | Classify users as buyers (1) or non-buyers (0) from age and salary | 91% |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label.
2. Splits the data 75/25 into train and test sets and scales the features with `StandardScaler`. Trees don't need scaling, but it keeps the boundary plots consistent with the other classifiers.
3. Fits `DecisionTreeClassifier(criterion='entropy', random_state=0)`, which splits the data on the feature values that reduce entropy the most.
4. Predicts one new user (age 30, salary $87,000) and then the whole test set.
5. Prints the confusion matrix and accuracy.
6. Plots the decision boundary on the training set and the test set.

## Results

Confusion matrix on the 100 test users:

|  | Predicted no | Predicted yes |
|---|---|---|
| **Actual no** | 62 | 6 |
| **Actual yes** | 3 | 29 |

That's an accuracy of **91%**. The boundary is made of rectangles, and the tree fits some small regions of the training set too closely, which shows up as a few extra false positives on the test set.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

> The decision boundary plots take a few minutes to draw because they predict every point on a fine grid.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
