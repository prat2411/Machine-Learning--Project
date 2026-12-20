# Linear Discriminant Analysis (LDA)

Shrinking 13 chemical measurements of wines down to 2 features, then classifying each wine into one of three customer segments.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [linear_discriminant_analysis.ipynb](linear_discriminant_analysis.ipynb) | `Wine.csv` (178 wines, 13 features) | Predict the customer segment (1, 2 or 3) from 2 extracted features | 100% |

## What the notebook does

1. Loads the 13 chemical features (alcohol, malic acid, flavanoids, color intensity and so on) and the `Customer_Segment` label.
2. Splits the data 80/20 into train and test sets and scales the features with `StandardScaler`.
3. Applies `LinearDiscriminantAnalysis(n_components=2)`, which uses the labels to find the two directions that best separate the segments.
4. Trains `LogisticRegression` on the 2 new features.
5. Prints the confusion matrix and accuracy.
6. Plots the decision regions for the three segments on the training set and the test set.

## Results

Confusion matrix on the 36 test wines:

|  | Predicted 1 | Predicted 2 | Predicted 3 |
|---|---|---|---|
| **Actual 1** | 14 | 0 | 0 |
| **Actual 2** | 0 | 16 | 0 |
| **Actual 3** | 0 | 0 | 6 |

That's an accuracy of **100%**. Because LDA uses the labels when it picks its two directions, the segments separate cleanly, and every test wine is classified correctly.


## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
