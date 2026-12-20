# K-Nearest Neighbors (KNN)

Predicting whether a social network user buys a product after seeing an ad, by looking at the most similar users.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [k_nearest_neighbors.ipynb](k_nearest_neighbors.ipynb) | `Social_Network_Ads.csv` (400 rows) | Classify users as buyers (1) or non-buyers (0) from age and salary | 93% |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label.
2. Splits the data 75/25 into train and test sets and scales the features with `StandardScaler`. KNN uses distances, so scaling matters.
3. Fits `KNeighborsClassifier` (5 neighbors, Euclidean distance).
4. Predicts one new user (age 30, salary $87,000) and then the whole test set.
5. Prints the confusion matrix and accuracy.
6. Plots the decision boundary on the training set and the test set.

## Results

Confusion matrix on the 100 test users:

|  | Predicted no | Predicted yes |
|---|---|---|
| **Actual no** | 64 | 4 |
| **Actual yes** | 3 | 29 |

That's an accuracy of **93%**, up from 89% with logistic regression. KNN's boundary can curve, so it catches the older, lower-salary buyers that a straight line misses.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

> The decision boundary plots take a few minutes to draw because they predict every point on a fine grid.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
