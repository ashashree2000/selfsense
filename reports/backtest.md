# Forecast backtest (SYNTHETIC data, as of 2026-12-05)

Horizon 14 days. 20 rolling backtest origins (2026-01-31 .. 2026-10-24), holdout origins ['2026-11-07', '2026-11-21'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.476 | -0.310 | 0.764 | -0.005 | 0.764 | 407 |
| holt_winters | 0.495 | -0.284 | 0.777 | 0.005 | 0.769 | 407 |
| moving_average | 0.534 | -0.227 | 0.841 | 0.092 | 0.708 | 407 |
| seasonal_naive | 0.691 | 0.000 | 1.059 | -0.015 | 0.826 | 407 |
| selected_per_category | 0.501 | -0.274 | 0.785 | 0.057 | 0.749 | 407 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.499 | 0.753 | -0.044 | 4029 |
| holt_winters | 0.508 | 0.768 | -0.015 | 4029 |
| moving_average | 0.525 | 0.789 | -0.008 | 4029 |
| seasonal_naive | 0.689 | 1.033 | -0.013 | 4029 |
| selected_per_category | 0.498 | 0.752 | -0.034 | 4029 |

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
| gbm | 150ml | 0.508 | 0.846 | -0.115 | 25 |
| gbm | 180ml | 0.436 | 0.763 | -0.070 | 75 |
| gbm | 375ml | 0.567 | 0.830 | -0.200 | 76 |
| gbm | 750ml | 0.604 | 0.713 | -0.130 | 51 |
| gbm | 90ml | 0.395 | 0.703 | 0.018 | 78 |
| gbm | Beer | 0.527 | 0.665 | 0.196 | 51 |
| gbm | Wine | 0.847 | 0.874 | -0.058 | 51 |
| holt_winters | 150ml | 0.472 | 0.786 | -0.197 | 25 |
| holt_winters | 180ml | 0.468 | 0.802 | -0.107 | 75 |
| holt_winters | 375ml | 0.570 | 0.834 | -0.224 | 76 |
| holt_winters | 750ml | 0.595 | 0.705 | -0.133 | 51 |
| holt_winters | 90ml | 0.362 | 0.653 | -0.079 | 78 |
| holt_winters | Beer | 0.654 | 0.826 | 0.508 | 51 |
| holt_winters | Wine | 0.838 | 0.863 | -0.177 | 51 |
| moving_average | 150ml | 0.673 | 1.119 | 0.108 | 25 |
| moving_average | 180ml | 0.511 | 0.872 | -0.035 | 75 |
| moving_average | 375ml | 0.626 | 0.918 | -0.156 | 76 |
| moving_average | 750ml | 0.615 | 0.733 | -0.167 | 51 |
| moving_average | 90ml | 0.366 | 0.658 | 0.015 | 78 |
| moving_average | Beer | 0.695 | 0.881 | 0.568 | 51 |
| moving_average | Wine | 0.864 | 0.890 | -0.073 | 51 |
| seasonal_naive | 150ml | 0.477 | 0.794 | -0.053 | 25 |
| seasonal_naive | 180ml | 0.676 | 1.148 | -0.024 | 75 |
| seasonal_naive | 375ml | 0.655 | 0.949 | -0.306 | 76 |
| seasonal_naive | 750ml | 0.878 | 1.030 | -0.184 | 51 |
| seasonal_naive | 90ml | 0.641 | 1.156 | 0.077 | 78 |
| seasonal_naive | Beer | 0.772 | 0.962 | 0.046 | 51 |
| seasonal_naive | Wine | 1.170 | 1.203 | -0.113 | 51 |
| selected_per_category | 150ml | 0.508 | 0.846 | -0.115 | 25 |
| selected_per_category | 180ml | 0.436 | 0.763 | -0.070 | 75 |
| selected_per_category | 375ml | 0.567 | 0.830 | -0.200 | 76 |
| selected_per_category | 750ml | 0.604 | 0.713 | -0.130 | 51 |
| selected_per_category | 90ml | 0.395 | 0.703 | 0.018 | 78 |
| selected_per_category | Beer | 0.654 | 0.826 | 0.508 | 51 |
| selected_per_category | Wine | 0.847 | 0.874 | -0.058 | 51 |
