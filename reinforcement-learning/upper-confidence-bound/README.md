# Upper Confidence Bound (UCB)

Choosing which of 10 ad designs to show each user, learning from clicks as it goes, so the best ad gets shown the most.

| Notebook | Dataset | Goal |
|---|---|---|
| [upper_confidence_bound.ipynb](upper_confidence_bound.ipynb) | `Ads_CTR_Optimisation.csv` (10,000 rounds × 10 ads) | Find the ad with the highest click-through rate while collecting as many clicks as possible |

## What the notebook does

The dataset is a simulation. Each row is one user, and each column says whether that user would click (1) or not (0) on that ad.

1. For each of the 10,000 rounds, it computes an upper confidence bound for each ad: the ad's average reward plus a bonus that shrinks the more often the ad has been shown.
2. It shows the ad with the highest bound, records whether the user clicked, and updates that ad's counts.
3. It plots a histogram of how often each ad was chosen.

## Results

UCB settles on **ad 5 (index 4)**, which is the best ad with a true click-through rate of 27%. It shows that ad 6,323 times out of 10,000 and collects **2,178 clicks**, compared with about 1,250 from showing ads at random.

> **Fix:** In the original notebook, the lines that record the chosen ad and its reward were indented inside the loop over ads, so they ran 10 times per round. They now run once per round, after the best ad is picked.

## Run it

Open the notebook in Colab or Jupyter, keeping the CSV in the same folder.

```bash
pip install -r ../../requirements.txt
jupyter notebook
```

## Credits

Built while following the *Machine Learning A-Z* course by Kirill Eremenko and Hadelin de Ponteves (SuperDataScience). The dataset comes from the course.
