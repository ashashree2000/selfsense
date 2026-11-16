# Forecast backtest (SYNTHETIC data, as of 2026-11-21)

Horizon 14 days. 20 rolling backtest origins (2026-01-17 .. 2026-10-10), holdout origins ['2026-10-24', '2026-11-07'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.507 | -0.301 | 0.785 | -0.042 | 0.755 | 409 |
| holt_winters | 0.518 | -0.286 | 0.796 | -0.035 | 0.770 | 409 |
| moving_average | 0.579 | -0.202 | 0.880 | 0.076 | 0.699 | 409 |
| seasonal_naive | 0.725 | 0.000 | 1.102 | 0.125 | 0.790 | 409 |
| selected_per_category | 0.513 | -0.293 | 0.790 | -0.000 | 0.758 | 409 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.500 | 0.753 | -0.037 | 4021 |
| holt_winters | 0.512 | 0.771 | 0.004 | 4021 |
| moving_average | 0.529 | 0.791 | 0.009 | 4021 |
| seasonal_naive | 0.698 | 1.041 | 0.001 | 4021 |
| selected_per_category | 0.500 | 0.752 | -0.026 | 4021 |

## Model selected per category (lowest backtest WAPE)

- 150ml: gbm
- 180ml: gbm
- 375ml: gbm
- 750ml: gbm
- 90ml: gbm
- Beer: holt_winters
- Wine: gbm

## Festival days

Backtest windows:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.462 | -0.295 | 79 |
| holt_winters | 0.536 | -0.467 | 79 |
| moving_average | 0.554 | -0.488 | 79 |
| seasonal_naive | 0.624 | -0.540 | 79 |
| selected_per_category | 0.447 | -0.275 | 79 |

Holdout:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.564 | 0.240 | 14 |
| holt_winters | 0.463 | -0.277 | 14 |
| moving_average | 0.490 | -0.351 | 14 |
| seasonal_naive | 0.592 | 0.082 | 14 |
| selected_per_category | 0.564 | 0.240 | 14 |

## Holdout by category

| model | category | wape | mase | bias | n |
|---|---|---|---|---|---|
| gbm | 150ml | 0.547 | 0.904 | -0.091 | 26 |
| gbm | 180ml | 0.467 | 0.784 | -0.070 | 77 |
| gbm | 375ml | 0.581 | 0.702 | -0.135 | 72 |
| gbm | 750ml | 0.661 | 0.721 | -0.149 | 53 |
| gbm | 90ml | 0.420 | 0.767 | -0.024 | 80 |
| gbm | Beer | 0.571 | 0.946 | 0.018 | 47 |
| gbm | Wine | 0.846 | 0.786 | -0.006 | 54 |
| holt_winters | 150ml | 0.522 | 0.862 | -0.146 | 26 |
| holt_winters | 180ml | 0.507 | 0.844 | -0.089 | 77 |
| holt_winters | 375ml | 0.586 | 0.712 | -0.155 | 72 |
| holt_winters | 750ml | 0.665 | 0.726 | -0.109 | 53 |
| holt_winters | 90ml | 0.413 | 0.748 | -0.100 | 80 |
| holt_winters | Beer | 0.597 | 0.991 | 0.200 | 47 |
| holt_winters | Wine | 0.840 | 0.780 | -0.097 | 54 |
| moving_average | 150ml | 0.652 | 1.076 | 0.065 | 26 |
| moving_average | 180ml | 0.561 | 0.924 | -0.003 | 77 |
| moving_average | 375ml | 0.651 | 0.795 | 0.032 | 72 |
| moving_average | 750ml | 0.697 | 0.770 | -0.110 | 53 |
| moving_average | 90ml | 0.465 | 0.842 | -0.050 | 80 |
| moving_average | Beer | 0.665 | 1.103 | 0.394 | 47 |
| moving_average | Wine | 0.876 | 0.810 | 0.011 | 54 |
| seasonal_naive | 150ml | 0.522 | 0.862 | 0.007 | 26 |
| seasonal_naive | 180ml | 0.740 | 1.235 | 0.083 | 77 |
| seasonal_naive | 375ml | 0.807 | 0.989 | 0.048 | 72 |
| seasonal_naive | 750ml | 0.789 | 0.870 | -0.305 | 53 |
| seasonal_naive | 90ml | 0.698 | 1.270 | 0.139 | 80 |
| seasonal_naive | Beer | 0.725 | 1.223 | 0.289 | 47 |
| seasonal_naive | Wine | 1.140 | 1.052 | 0.060 | 54 |
| selected_per_category | 150ml | 0.547 | 0.904 | -0.091 | 26 |
| selected_per_category | 180ml | 0.467 | 0.784 | -0.070 | 77 |
| selected_per_category | 375ml | 0.581 | 0.702 | -0.135 | 72 |
| selected_per_category | 750ml | 0.661 | 0.721 | -0.149 | 53 |
| selected_per_category | 90ml | 0.420 | 0.767 | -0.024 | 80 |
| selected_per_category | Beer | 0.597 | 0.991 | 0.200 | 47 |
| selected_per_category | Wine | 0.846 | 0.786 | -0.006 | 54 |
