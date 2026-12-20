# Thompson Sampling

Choosing which of 10 ad designs to show each user with Bayesian sampling, so the best ad gets shown the most.

| Notebook | Dataset | Goal |
|---|---|---|
| [thompson_sampling.ipynb](thompson_sampling.ipynb) | `Ads_CTR_Optimisation.csv` (10,000 rounds × 10 ads) | Find the ad with the highest click-through rate while collecting as many clicks as possible |

## What the notebook does

The dataset is a simulation. Each row is one user, and each column says whether that user would click (1) or not (0) on that ad.

1. Keeps a count of clicks and non-clicks for each ad.
2. In each of the 10,000 rounds, draws a random value for each ad from a Beta distribution built from those counts, and shows the ad with the highest draw.
3. Updates that ad's counts with the result.
4. Plots a histogram of how often each ad was chosen.

## Results

Thompson sampling quickly settles on **ad 5 (index 4)**, which is the best ad with a true click-through rate of 27%, and shows it far more than any other. It usually collects around **2,600 clicks**, more than [UCB](../upper-confidence-bound) (2,178), because it explores more efficiently. The exact number changes from run to run because the sampling is random.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
