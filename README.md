# Machine Learning Projects

Hands-on machine learning notebooks in Python and scikit-learn, one folder per technique. Each folder has its notebook, the dataset it uses and a README with the results.

## Projects

| Topic | Project | What it does |
|---|---|---|
| Regression | [Linear regression](regression/linear-regression) | Salary from experience (simple) and startup profit from spending (multiple) |
| Regression | [Polynomial regression](regression/polynomial-regression) | Salary from position level with a degree-4 curve vs. a straight line |
| Regression | [Support vector regression](regression/support-vector-regression) | Salary from position level with an RBF-kernel SVR |
| Regression | [Decision tree regression](regression/decision-tree-regression) | Salary from position level with a single decision tree |
| Regression | [Random forest regression](regression/random-forest-regression) | Salary from position level with an ensemble of 10 trees |
| Classification | [Logistic regression](classification/logistic-regression) | Will a user buy after seeing an ad? (89% accuracy) |
| Classification | [K-nearest neighbors](classification/k-nearest-neighbors) | Same ad-purchase task with KNN (93% accuracy) |
| Classification | [Support vector machine](classification/support-vector-machine) | Same task with a linear SVM (90% accuracy) |
| Classification | [Kernel SVM](classification/kernel-svm) | Same task with an RBF-kernel SVM (93% accuracy) |
| Classification | [Naive Bayes](classification/naive-bayes) | Same task with Gaussian naive Bayes (90% accuracy) |
| Classification | [Decision tree classification](classification/decision-tree-classification) | Same task with a decision tree (91% accuracy) |
| Clustering | [K-means clustering](clustering/k-means-clustering) | Five mall customer segments by income and spending |
| Clustering | [Hierarchical clustering](clustering/hierarchical-clustering) | The same segments found with a dendrogram and Ward linkage |
| Association rules | [Apriori](association-rules/apriori) | Grocery products that are bought together, ranked by lift |
| Association rules | [Eclat](association-rules/eclat) | The most frequent product pairs, ranked by support |
| Reinforcement learning | [Upper confidence bound](reinforcement-learning/upper-confidence-bound) | Picks the best of 10 ads from click feedback (2,178 clicks) |
| Reinforcement learning | [Thompson sampling](reinforcement-learning/thompson-sampling) | Same ad problem with Bayesian sampling (about 2,600 clicks) |
| Dimensionality reduction | [PCA](dimensionality-reduction/principal-component-analysis) | 13 wine features down to 2, then classify the segment (97.2%) |
| Dimensionality reduction | [LDA](dimensionality-reduction/linear-discriminant-analysis) | Same wine task with LDA (100%) |
| Dimensionality reduction | [Kernel PCA](dimensionality-reduction/kernel-pca) | Same wine task with RBF kernel PCA (100%) |
| Model selection | [Grid search](model-selection-boosting/grid-search) | Tune an SVM with GridSearchCV and 10-fold cross-validation |
| Boosting | [XGBoost](model-selection-boosting/xgboost) | Benign vs. malignant tumours (97.1% accuracy) |
| NLP | [Review sentiment (bag of words)](natural-language-processing/bag-of-words-sentiment) | Positive vs. negative restaurant reviews with NLTK and naive Bayes (73%) |
| Deep learning | [Artificial neural network](deep-learning/artificial-neural-network) | Bank customer churn with a Keras ANN (~86%) |
| Deep learning | [Convolutional neural network](deep-learning/convolutional-neural-network) | Cats vs. dogs image classifier with Keras (78.7%) |

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook
```

Or open any notebook in Google Colab and upload the CSV next to it.

## Credits

These notebooks were built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience).
