# Eclat (Association Rule Learning)

Finding the pairs of products that are bought together most often in a grocery store.

| Notebook | Dataset | Goal |
|---|---|---|
| [eclat.ipynb](eclat.ipynb) | `Market_Basket_Optimisation.csv` (7,501 baskets) | Find the most common two-product sets |

## What the notebook does

1. Installs `apyori`.
2. Loads the baskets and turns each row into a list of up to 20 products.
3. Mines two-product sets with the same thresholds as Apriori (`min_support=0.003`, `min_lift=3`).
4. Keeps only the support of each pair, which is what Eclat cares about, and sorts by support.

Eclat is a simpler cousin of Apriori. It ranks product sets only by how often they appear together, without confidence or lift. This notebook uses the `apyori` library to get the frequent pairs and then sorts them by support, which gives the same ranking Eclat would.

## Results

The product pairs bought together most often:

| Product 1 | Product 2 | Support (share of all baskets) |
|---|---|---|
| herb & pepper | ground beef | 1.60% |
| whole wheat pasta | olive oil | 0.80% |
| pasta | escalope | 0.59% |
| mushroom cream sauce | escalope | 0.57% |
| tomato sauce | ground beef | 0.53% |

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt apyori
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
