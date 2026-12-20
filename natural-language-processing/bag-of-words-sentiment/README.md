# NLP: Restaurant Review Sentiment (Bag of Words)

Classifying restaurant reviews as positive or negative from their text.

| Notebook | Dataset | Goal | Test accuracy |
|---|---|---|---|
| [natural_language_processing.ipynb](natural_language_processing.ipynb) | `Restaurant_Reviews.tsv` (1,000 reviews) | Predict whether a review liked the restaurant (1) or not (0) | 73% |

## What the notebook does

1. Loads the reviews from a tab-separated file. `quoting=3` ignores double quotes inside the reviews.
2. Cleans each review: keeps only letters, lowercases, removes English stopwords with NLTK (but keeps "not", since it flips the meaning), and stems each word with the Porter stemmer. For example, "Crust is not good." becomes `crust not good`.
3. Builds a **bag-of-words** matrix with `CountVectorizer(max_features=1500)`: one column per common word, counting how often it appears in each review.
4. Splits the data 80/20 and trains a Gaussian naive Bayes classifier.
5. Prints predicted vs. actual labels, the confusion matrix and the accuracy.

## Results

Confusion matrix on the 200 test reviews:

|  | Predicted negative | Predicted positive |
|---|---|---|
| **Actual negative** | 55 | 42 |
| **Actual positive** | 12 | 91 |

That's an accuracy of **73%**. The model finds most positive reviews but labels many negative ones as positive. With only 1,000 short reviews, a simple word-count model has limited context. Classifiers like logistic regression or an SVM usually do better on this kind of sparse text data.

## Run it

Open the notebook in Colab or Jupyter, keeping the TSV file in the same folder.

```bash
pip install -r ../../requirements.txt nltk
jupyter notebook
```

The notebook downloads NLTK's stopword list the first time it runs.

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
