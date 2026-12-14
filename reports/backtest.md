# Forecast backtest (SYNTHETIC data, as of 2026-12-19)

Horizon 14 days. 20 rolling backtest origins (2026-02-14 .. 2026-11-07), holdout origins ['2026-11-21', '2026-12-05'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.464 | -0.194 | 0.814 | -0.065 | 0.749 | 387 |
| holt_winters | 0.465 | -0.191 | 0.806 | -0.052 | 0.767 | 387 |
| moving_average | 0.469 | -0.184 | 0.833 | -0.043 | 0.770 | 387 |
| seasonal_naive | 0.575 | 0.000 | 1.009 | -0.103 | 0.837 | 387 |
| selected_per_category | 0.464 | -0.194 | 0.814 | -0.065 | 0.749 | 387 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.497 | 0.751 | -0.049 | 4034 |
| holt_winters | 0.508 | 0.770 | -0.019 | 4034 |
| moving_average | 0.530 | 0.795 | -0.005 | 4034 |
| seasonal_naive | 0.694 | 1.040 | -0.007 | 4034 |
| selected_per_category | 0.497 | 0.751 | -0.049 | 4034 |

## Model selected per category (lowest backtest WAPE)

- 150ml: gbm
- 180ml: gbm
- 375ml: gbm
- 750ml: gbm
- 90ml: gbm
- Beer: gbm
- Wine: gbm

## Festival days

Backtest windows:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.474 | -0.232 | 93 |
| holt_winters | 0.528 | -0.445 | 93 |
| moving_average | 0.546 | -0.472 | 93 |
| seasonal_naive | 0.621 | -0.466 | 93 |
| selected_per_category | 0.474 | -0.232 | 93 |

## Holdout by category

| model | category | wape | mase | bias | n |
|---|---|---|---|---|---|
| gbm | 150ml | 0.470 | 0.901 | -0.279 | 23 |
| gbm | 180ml | 0.412 | 0.707 | -0.058 | 75 |
| gbm | 375ml | 0.569 | 0.822 | -0.041 | 76 |
| gbm | 750ml | 0.740 | 0.758 | 0.072 | 49 |
| gbm | 90ml | 0.413 | 0.815 | -0.076 | 76 |
| gbm | Beer | 0.459 | 0.648 | 0.011 | 51 |
| gbm | Wine | 0.838 | 1.258 | -0.345 | 37 |
| holt_winters | 150ml | 0.440 | 0.844 | -0.290 | 23 |
| holt_winters | 180ml | 0.414 | 0.701 | -0.030 | 75 |
| holt_winters | 375ml | 0.536 | 0.766 | -0.119 | 76 |
| holt_winters | 750ml | 0.707 | 0.730 | 0.006 | 49 |
| holt_winters | 90ml | 0.392 | 0.786 | -0.147 | 76 |
| holt_winters | Beer | 0.528 | 0.742 | 0.230 | 51 |
| holt_winters | Wine | 0.862 | 1.302 | -0.429 | 37 |
| moving_average | 150ml | 0.497 | 0.954 | -0.130 | 23 |
| moving_average | 180ml | 0.448 | 0.761 | -0.010 | 75 |
| moving_average | 375ml | 0.609 | 0.870 | -0.047 | 76 |
| moving_average | 750ml | 0.735 | 0.760 | 0.141 | 49 |
| moving_average | 90ml | 0.389 | 0.781 | -0.100 | 76 |
| moving_average | Beer | 0.467 | 0.657 | 0.056 | 51 |
| moving_average | Wine | 0.849 | 1.275 | -0.351 | 37 |
| seasonal_naive | 150ml | 0.518 | 0.995 | -0.216 | 23 |
| seasonal_naive | 180ml | 0.528 | 0.892 | -0.039 | 75 |
| seasonal_naive | 375ml | 0.651 | 0.928 | -0.126 | 76 |
| seasonal_naive | 750ml | 1.000 | 1.037 | 0.098 | 49 |
| seasonal_naive | 90ml | 0.473 | 0.948 | -0.091 | 76 |
| seasonal_naive | Beer | 0.638 | 0.892 | -0.179 | 51 |
| seasonal_naive | Wine | 1.125 | 1.677 | -0.125 | 37 |
| selected_per_category | 150ml | 0.470 | 0.901 | -0.279 | 23 |
| selected_per_category | 180ml | 0.412 | 0.707 | -0.058 | 75 |
| selected_per_category | 375ml | 0.569 | 0.822 | -0.041 | 76 |
| selected_per_category | 750ml | 0.740 | 0.758 | 0.072 | 49 |
| selected_per_category | 90ml | 0.413 | 0.815 | -0.076 | 76 |
| selected_per_category | Beer | 0.459 | 0.648 | 0.011 | 51 |
| selected_per_category | Wine | 0.838 | 1.258 | -0.345 | 37 |
