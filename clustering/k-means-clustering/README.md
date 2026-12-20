# K-Means Clustering

Grouping mall customers into segments by their annual income and spending score, with no labels to learn from.

| Notebook | Dataset | Goal |
|---|---|---|
| [k_means_clustering.ipynb](k_means_clustering.ipynb) | `Mall_Customers.csv` (200 customers) | Find customer segments for targeted marketing |

## What the notebook does

1. Loads `Annual Income (k$)` and `Spending Score (1-100)` as the two features.
2. Runs `KMeans` with 1 to 10 clusters and plots the within-cluster sum of squares (WCSS) to apply the elbow method. The elbow is at **5 clusters**.
3. Fits `KMeans(n_clusters=5, init='k-means++', random_state=42)` and assigns each customer to a cluster.
4. Plots the five clusters and their centroids.

## Results

The five segments found:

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
