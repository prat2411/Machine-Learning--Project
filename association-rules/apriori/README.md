# Apriori (Association Rule Learning)

Finding products that are often bought together in a grocery store, to suggest "customers who bought X also bought Y" deals.

| Notebook | Dataset | Goal |
|---|---|---|
| [apriori.ipynb](apriori.ipynb) | `Market_Basket_Optimisation.csv` (7,501 baskets) | Find strong two-product buying rules |

## What the notebook does

1. Installs `apyori`, a small Apriori library.
2. Loads the baskets and turns each row into a list of up to 20 products.
3. Runs Apriori with `min_support=0.003`, `min_confidence=0.2`, `min_lift=3` and rules of exactly two products.
4. Puts the rules in a DataFrame and sorts them by lift.

## Results

The top rules by lift:

| If a customer buys | They're likely to buy | Support | Confidence | Lift |
|---|---|---|---|---|
| fromage blanc | honey | 0.33% | 24.5% | 5.16 |
| light cream | chicken | 0.45% | 29.1% | 4.84 |
| pasta | escalope | 0.59% | 37.3% | 4.70 |
| pasta | shrimp | 0.51% | 32.2% | 4.51 |
| whole wheat pasta | olive oil | 0.80% | 27.1% | 4.12 |

A lift of 5 means a customer who buys fromage blanc is five times more likely than average to also buy honey.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt apyori
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
