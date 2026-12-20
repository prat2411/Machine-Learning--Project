# Support Vector Machine (SVM)

Predicting whether a social network user buys a product after seeing an ad, with a linear support vector classifier.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [support_vector_machine.ipynb](support_vector_machine.ipynb) | `Social_Network_Ads.csv` (400 rows) | Classify users as buyers (1) or non-buyers (0) from age and salary | 90% |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label.
2. Splits the data 75/25 into train and test sets and scales the features with `StandardScaler`.
3. Fits `SVC(kernel='linear', random_state=0)`, which finds the straight line that separates the two classes with the widest margin.
4. Predicts one new user (age 30, salary $87,000) and then the whole test set.
5. Prints the confusion matrix and accuracy.
6. Plots the decision boundary on the training set and the test set.

## Results

Confusion matrix on the 100 test users:

|  | Predicted no | Predicted yes |
|---|---|---|
| **Actual no** | 66 | 2 |
| **Actual yes** | 8 | 24 |

That's an accuracy of **90%**. Like logistic regression, a linear SVM can only draw a straight boundary, so it scores about the same here.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

> The decision boundary plots take a few minutes to draw because they predict every point on a fine grid.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
