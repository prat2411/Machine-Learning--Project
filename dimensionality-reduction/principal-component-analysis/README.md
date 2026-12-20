# Principal Component Analysis (PCA)

Shrinking 13 chemical measurements of wines down to 2 features, then classifying each wine into one of three customer segments.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [principal_component_analysis.ipynb](principal_component_analysis.ipynb) | `Wine.csv` (178 wines, 13 features) | Predict the customer segment (1, 2 or 3) from 2 extracted features | 97.2% |

## What the notebook does

1. Loads the 13 chemical features (alcohol, malic acid, flavanoids, color intensity and so on) and the `Customer_Segment` label.
2. Splits the data 80/20 into train and test sets and scales the features with `StandardScaler`.
3. Applies `PCA(n_components=2)`, which finds the two directions with the most variance. PCA doesn't look at the labels.
4. Trains `LogisticRegression` on the 2 new features.
5. Prints the confusion matrix and accuracy.
6. Plots the decision regions for the three segments on the training set and the test set.

## Results

Confusion matrix on the 36 test wines:

|  | Predicted 1 | Predicted 2 | Predicted 3 |
|---|---|---|---|
| **Actual 1** | 14 | 0 | 0 |
| **Actual 2** | 1 | 15 | 0 |
| **Actual 3** | 0 | 0 | 6 |

That's an accuracy of **97.2%**. Two components keep enough information to separate the three segments, with just one wine misclassified.

> **Fixes:** The original notebook set `y` to all the feature columns instead of the label column, and assigned the scaled test set to `y_test` instead of `X_test`. It also stopped after training. Both bugs are fixed, and the evaluation and plot cells now match the other notebooks in this folder.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
