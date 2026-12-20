# Hierarchical Clustering

Grouping mall customers into segments by their annual income and spending score, by merging the closest customers step by step.

| Notebook | Dataset | Goal |
|---|---|---|
| [hierarchical_clustering.ipynb](hierarchical_clustering.ipynb) | `Mall_Customers.csv` (200 customers) | Find customer segments for targeted marketing |

## What the notebook does

1. Loads `Annual Income (k$)` and `Spending Score (1-100)` as the two features.
2. Draws a dendrogram with SciPy, using Ward linkage. The longest vertical gap suggests **5 clusters**.
3. Fits `AgglomerativeClustering(n_clusters=5, metric='euclidean', linkage='ward')`.
4. Plots the five clusters.

## Results

It finds the same five segments as [k-means](../k-means-clustering), with a few customers on the borders assigned differently:

| Segment | Annual income | Spending score | What it suggests |
|---|---|---|---|
| Low income, low spending | ~$26k | ~21 | Careful spenders, low priority for promotions |
| Low income, high spending | ~$26k | ~79 | Impulsive buyers who respond to deals |
| Average income, average spending | ~$55k | ~50 | The largest, mainstream group |
| High income, low spending | ~$88k | ~17 | Could spend more, a target for campaigns |
| High income, high spending | ~$87k | ~82 | The most valuable customers |

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
