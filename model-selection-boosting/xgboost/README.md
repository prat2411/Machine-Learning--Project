# XGBoost

Classifying breast tumours as benign or malignant with gradient-boosted trees.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [xg_boost.ipynb](xg_boost.ipynb) | `Data.csv` (683 tumour samples, 9 cell measurements) | Predict whether a tumour is benign or malignant | 97.1% |

## What the notebook does

1. Loads the cell measurements (clump thickness, cell size and shape uniformity, bare nuclei and so on) and the `Class` label.
2. Encodes the label as 0 and 1 with `LabelEncoder`.
3. Splits the data 80/20 into train and test sets.
4. Trains `XGBClassifier` with its default settings.
5. Prints the confusion matrix and accuracy, then runs 10-fold cross-validation.

## Results

Confusion matrix on the 137 test samples:

|  | Predicted benign | Predicted malignant |
|---|---|---|
| **Actual benign** | 93 | 3 |
| **Actual malignant** | 1 | 40 |

| Check | Result |
|---|---|
| Test set accuracy | 97.1% |
| 10-fold cross-validation | 95.98% ± 2.91% |

Only one malignant tumour is missed, and boosting scores well with no tuning or feature scaling.

> **Fix:** The original notebook failed with `ValueError: Invalid classes inferred from unique values of y. Expected: [0 1], got [2 4]`. Newer versions of XGBoost need labels numbered from 0, and the course file labels the classes 2 (benign) and 4 (malignant). A `LabelEncoder` step now converts them, so the notebook works with either version of the file.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt xgboost
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset is the Wisconsin Breast Cancer dataset, as provided by the course.
