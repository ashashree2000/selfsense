# Forecast backtest (SYNTHETIC data, as of 2026-12-12)

Horizon 14 days. 20 rolling backtest origins (2026-02-07 .. 2026-10-31), holdout origins ['2026-11-14', '2026-11-28'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.474 | -0.251 | 0.758 | -0.003 | 0.758 | 405 |
| holt_winters | 0.487 | -0.231 | 0.766 | 0.008 | 0.780 | 405 |
| moving_average | 0.507 | -0.199 | 0.809 | 0.097 | 0.721 | 405 |
| seasonal_naive | 0.633 | 0.000 | 1.023 | 0.028 | 0.812 | 405 |
| selected_per_category | 0.465 | -0.265 | 0.751 | -0.041 | 0.780 | 405 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.501 | 0.760 | -0.058 | 4026 |
| holt_winters | 0.507 | 0.769 | -0.023 | 4026 |
| moving_average | 0.529 | 0.796 | -0.010 | 4026 |
| seasonal_naive | 0.676 | 1.018 | -0.003 | 4026 |
| selected_per_category | 0.499 | 0.758 | -0.048 | 4026 |

## Model selected per category (lowest backtest WAPE)

- 150ml: gbm
- 180ml: gbm
- 375ml: gbm
- 750ml: gbm
- 90ml: holt_winters
- Beer: gbm
- Wine: gbm

## Festival days

Backtest windows:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.478 | -0.182 | 93 |
| holt_winters | 0.535 | -0.459 | 93 |
| moving_average | 0.546 | -0.477 | 93 |
| seasonal_naive | 0.574 | -0.511 | 93 |
| selected_per_category | 0.482 | -0.287 | 93 |

## Holdout by category

| model | category | wape | mase | bias | n |
|---|---|---|---|---|---|
| gbm | 150ml | 0.506 | 0.955 | -0.299 | 23 |
| gbm | 180ml | 0.452 | 0.747 | -0.043 | 75 |
| gbm | 375ml | 0.555 | 0.725 | -0.015 | 79 |
| gbm | 750ml | 0.691 | 0.714 | 0.074 | 51 |
| gbm | 90ml | 0.395 | 0.717 | 0.005 | 77 |
| gbm | Beer | 0.501 | 0.659 | 0.131 | 53 |
| gbm | Wine | 0.787 | 0.962 | -0.207 | 47 |
| holt_winters | 150ml | 0.495 | 0.934 | -0.305 | 23 |
| holt_winters | 180ml | 0.471 | 0.760 | -0.006 | 75 |
| holt_winters | 375ml | 0.549 | 0.710 | -0.109 | 79 |
| holt_winters | 750ml | 0.653 | 0.673 | 0.020 | 51 |
| holt_winters | 90ml | 0.369 | 0.682 | -0.103 | 77 |
| holt_winters | Beer | 0.592 | 0.766 | 0.391 | 53 |
| holt_winters | Wine | 0.833 | 1.023 | -0.334 | 47 |
| moving_average | 150ml | 0.555 | 1.047 | -0.090 | 23 |
| moving_average | 180ml | 0.490 | 0.802 | 0.073 | 75 |
| moving_average | 375ml | 0.635 | 0.825 | 0.060 | 79 |
| moving_average | 750ml | 0.648 | 0.668 | 0.078 | 51 |
| moving_average | 90ml | 0.368 | 0.677 | 0.026 | 77 |
| moving_average | Beer | 0.611 | 0.806 | 0.361 | 53 |
| moving_average | Wine | 0.859 | 1.049 | -0.253 | 47 |
| seasonal_naive | 150ml | 0.569 | 1.074 | -0.219 | 23 |
| seasonal_naive | 180ml | 0.694 | 1.094 | 0.069 | 75 |
| seasonal_naive | 375ml | 0.840 | 1.099 | 0.223 | 79 |
| seasonal_naive | 750ml | 0.976 | 0.973 | 0.229 | 51 |
| seasonal_naive | 90ml | 0.457 | 0.841 | -0.063 | 77 |
| seasonal_naive | Beer | 0.681 | 0.886 | 0.142 | 53 |
| seasonal_naive | Wine | 1.017 | 1.263 | -0.362 | 47 |
| selected_per_category | 150ml | 0.506 | 0.955 | -0.299 | 23 |
| selected_per_category | 180ml | 0.452 | 0.747 | -0.043 | 75 |
| selected_per_category | 375ml | 0.555 | 0.725 | -0.015 | 79 |
| selected_per_category | 750ml | 0.691 | 0.714 | 0.074 | 51 |
| selected_per_category | 90ml | 0.369 | 0.682 | -0.103 | 77 |
| selected_per_category | Beer | 0.501 | 0.659 | 0.131 | 53 |
| selected_per_category | Wine | 0.787 | 0.962 | -0.207 | 47 |
