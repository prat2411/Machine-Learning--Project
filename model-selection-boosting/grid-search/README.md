# Grid Search and k-Fold Cross-Validation

Tuning a kernel SVM's settings and checking how reliable its accuracy is, on the ad-purchase dataset.

| Notebook | Dataset | Goal |
|---|---|---|
| [grid_search.ipynb](grid_search.ipynb) | `Social_Network_Ads.csv` (400 rows) | Find the best SVM settings and get a more trustworthy accuracy estimate |

## What the notebook does

1. Loads `Age` and `EstimatedSalary` as features and `Purchased` as the label, splits the data 75/25, and scales the features.
2. Trains an RBF-kernel `SVC` and checks it on the test set.
3. Runs **10-fold cross-validation** on the training set to see how much the accuracy varies across different slices of the data.
4. Runs **`GridSearchCV`** over 40 combinations: a linear kernel with C in {0.25, 0.5, 0.75, 1}, and an RBF kernel with the same C values and gamma from 0.1 to 0.9.
5. Plots the decision boundary on the training set and the test set.

## Results

| Check | Result |
|---|---|
| Test set accuracy (default SVM) | 93% |
| 10-fold cross-validation | 90.33% ± 6.57% |
| Best grid search score | 90.67% |
| Best settings | `kernel='rbf'`, `C=0.5`, `gamma=0.6` |

Cross-validation shows the 93% test score was a little lucky. Across 10 folds the model averages about 90%. The grid search finds a small improvement over the default settings.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
