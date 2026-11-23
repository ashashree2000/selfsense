# Forecast backtest (SYNTHETIC data, as of 2026-11-28)

Horizon 14 days. 20 rolling backtest origins (2026-01-24 .. 2026-10-17), holdout origins ['2026-10-31', '2026-11-14'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.498 | -0.294 | 0.786 | -0.032 | 0.757 | 403 |
| holt_winters | 0.523 | -0.259 | 0.805 | -0.026 | 0.757 | 403 |
| moving_average | 0.575 | -0.186 | 0.874 | 0.102 | 0.677 | 403 |
| seasonal_naive | 0.706 | 0.000 | 1.093 | 0.042 | 0.777 | 403 |
| selected_per_category | 0.497 | -0.296 | 0.785 | -0.065 | 0.762 | 403 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.504 | 0.758 | -0.051 | 4019 |
| holt_winters | 0.508 | 0.766 | -0.011 | 4019 |
| moving_average | 0.530 | 0.794 | 0.002 | 4019 |
| seasonal_naive | 0.674 | 1.012 | -0.003 | 4019 |
| selected_per_category | 0.502 | 0.756 | -0.037 | 4019 |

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
| gbm | 0.464 | -0.245 | 79 |
| holt_winters | 0.543 | -0.479 | 79 |
| moving_average | 0.547 | -0.488 | 79 |
| seasonal_naive | 0.572 | -0.526 | 79 |
| selected_per_category | 0.492 | -0.321 | 79 |

Holdout:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.578 | 0.290 | 14 |
| holt_winters | 0.461 | -0.303 | 14 |
| moving_average | 0.542 | -0.399 | 14 |
| seasonal_naive | 0.582 | -0.398 | 14 |
| selected_per_category | 0.406 | -0.031 | 14 |

## Holdout by category

| model | category | wape | mase | bias | n |
|---|---|---|---|---|---|
| gbm | 150ml | 0.526 | 0.883 | -0.141 | 24 |
| gbm | 180ml | 0.462 | 0.830 | -0.132 | 74 |
| gbm | 375ml | 0.553 | 0.726 | -0.175 | 73 |
| gbm | 750ml | 0.667 | 0.733 | -0.078 | 52 |
| gbm | 90ml | 0.417 | 0.769 | -0.053 | 78 |
| gbm | Beer | 0.555 | 0.785 | 0.193 | 50 |
| gbm | Wine | 0.998 | 0.847 | 0.127 | 52 |
| holt_winters | 150ml | 0.483 | 0.810 | -0.169 | 24 |
| holt_winters | 180ml | 0.507 | 0.906 | -0.117 | 74 |
| holt_winters | 375ml | 0.565 | 0.744 | -0.190 | 73 |
| holt_winters | 750ml | 0.649 | 0.709 | -0.082 | 52 |
| holt_winters | 90ml | 0.413 | 0.760 | -0.149 | 78 |
| holt_winters | Beer | 0.645 | 0.906 | 0.389 | 50 |
| holt_winters | Wine | 0.960 | 0.813 | -0.023 | 52 |
| moving_average | 150ml | 0.633 | 1.061 | 0.047 | 24 |
| moving_average | 180ml | 0.546 | 0.967 | -0.070 | 74 |
| moving_average | 375ml | 0.606 | 0.798 | 0.032 | 73 |
| moving_average | 750ml | 0.652 | 0.712 | -0.030 | 52 |
| moving_average | 90ml | 0.449 | 0.822 | -0.042 | 78 |
| moving_average | Beer | 0.723 | 1.031 | 0.586 | 50 |
| moving_average | Wine | 1.000 | 0.847 | 0.135 | 52 |
| seasonal_naive | 150ml | 0.827 | 1.387 | 0.039 | 24 |
| seasonal_naive | 180ml | 0.708 | 1.235 | -0.087 | 74 |
| seasonal_naive | 375ml | 0.832 | 1.094 | 0.117 | 73 |
| seasonal_naive | 750ml | 0.925 | 0.983 | 0.129 | 52 |
| seasonal_naive | 90ml | 0.525 | 0.977 | -0.105 | 78 |
| seasonal_naive | Beer | 0.823 | 1.154 | 0.361 | 50 |
| seasonal_naive | Wine | 1.159 | 0.982 | 0.159 | 52 |
| selected_per_category | 150ml | 0.526 | 0.883 | -0.141 | 24 |
| selected_per_category | 180ml | 0.462 | 0.830 | -0.132 | 74 |
| selected_per_category | 375ml | 0.553 | 0.726 | -0.175 | 73 |
| selected_per_category | 750ml | 0.667 | 0.733 | -0.078 | 52 |
| selected_per_category | 90ml | 0.413 | 0.760 | -0.149 | 78 |
| selected_per_category | Beer | 0.555 | 0.785 | 0.193 | 50 |
| selected_per_category | Wine | 0.998 | 0.847 | 0.127 | 52 |
