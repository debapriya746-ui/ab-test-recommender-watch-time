# A/B Test: Does a New Recommendation Algorithm Increase Watch Time?

A streaming service tested a new video-recommendation algorithm (the **challenger**) against its current one (the **benchmark**). This project analyzes the experiment and turns the results into a recommendation for non-technical decision makers.

Team project (3 people), *Data Inquiry: A/B Experiments*, University of Connecticut, October 2025.

**Portfolio write-up:** https://debapriya746-ui.github.io/#/projects/ab-test-recommender

## The question

Does the challenger increase customers' average daily watch time over one week, compared with the benchmark?

The benchmark was already strong, so only about a third of customers were assigned to the challenger to limit risk.

## Data

322 customers (one brand-new customer with zero watch time and zero tenure was removed from 323), randomly assigned:

| | Benchmark | Challenger |
|---|---|---|
| Customers | 203 | 119 (37%) |
| Average age | 21.17 years | 20.82 years |
| Average tenure | 0.61 years | 0.56 years |
| **Average watch time** | **122.94 min/day** | **132.61 min/day** |

Columns: `customer_id`, `recommender`, `age`, `tenure`, `watch_time_mins`. The notebook loads the data from the course's public GitHub file.

## Results

- **Difference:** +9.67 minutes per day for the challenger.
- **Significance:** Welch's t-test, t = 1.71, p = 0.089. Not significant at the 5% level; 95% CI about [−1.42, 20.76] minutes.
- **By tenure:** the gain appears among customers with a year or less on the platform (63% of the sample). For longer-tenure customers, the benchmark did as well or better, though those groups are small.
- **Sample size:** detecting a 9-minute effect (0.18 standard deviations) with 80% power needs about **1,002 customers** (370 challenger, 631 benchmark), about three times this sample.

## Recommendation

Don't replace the benchmark yet, and don't discard the challenger. Rerun the test with at least 1,000 customers over a month to reduce noise and check whether the early gain lasts.

## Limitations

- Underpowered for the effect size that matters.
- One week is short; a new algorithm can get a temporary novelty boost.
- This sample watches more than the average user (benchmark 122.94 vs. 115 minutes, p = 0.02), so results may not generalize.

## Run it

Open `ab_test_analysis.ipynb` in Jupyter or Google Colab. Requires `pandas`, `numpy`, `scipy`, `statsmodels`, `plotly`.

> Note: the confidence-interval cell was corrected after submission to use the standard error of the difference between groups.
