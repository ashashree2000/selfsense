# Forecast backtest (SYNTHETIC data, as of 2026-12-26)

Horizon 14 days. 20 rolling backtest origins (2026-02-21 .. 2026-11-14), holdout origins ['2026-11-28', '2026-12-12'].
Scoring excludes stock-out days (censored demand) and dry days. Intervals: 80% split-conformal (backtest residual quantiles 10%/90% per model x product x horizon bucket).

## Holdout (never used for selection)

| model | wape | wape_vs_naive | mase | bias | coverage_80 | n |
|---|---|---|---|---|---|---|
| gbm | 0.460 | -0.180 | 0.838 | -0.013 | 0.738 | 381 |
| holt_winters | 0.434 | -0.226 | 0.816 | -0.074 | 0.769 | 381 |
| moving_average | 0.448 | -0.202 | 0.837 | -0.070 | 0.793 | 381 |
| seasonal_naive | 0.561 | 0.000 | 1.044 | -0.051 | 0.811 | 381 |
| selected_per_category | 0.438 | -0.219 | 0.816 | -0.078 | 0.753 | 381 |

## Backtest (used for selection)

| model | wape | mase | bias | n |
|---|---|---|---|---|
| gbm | 0.501 | 0.761 | -0.054 | 4025 |
| holt_winters | 0.508 | 0.771 | -0.026 | 4025 |
| moving_average | 0.532 | 0.800 | -0.005 | 4025 |
| seasonal_naive | 0.677 | 1.022 | 0.003 | 4025 |
| selected_per_category | 0.499 | 0.760 | -0.046 | 4025 |

## Model selected per category (lowest backtest WAPE)

- 150ml: holt_winters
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
| holt_winters | 0.533 | -0.458 | 93 |
| moving_average | 0.546 | -0.477 | 93 |
| seasonal_naive | 0.574 | -0.511 | 93 |
| selected_per_category | 0.490 | -0.303 | 93 |

Holdout:

| model | wape | bias | n |
|---|---|---|---|
| gbm | 0.590 | 0.331 | 28 |
| holt_winters | 0.453 | -0.213 | 28 |
| moving_average | 0.453 | -0.223 | 28 |
| seasonal_naive | 0.489 | -0.120 | 28 |
| selected_per_category | 0.554 | -0.018 | 28 |

## Holdout by category

| model | category | wape | mase | bias | n |
|---|---|---|---|---|---|
| gbm | 150ml | 0.487 | 0.939 | -0.161 | 24 |
| gbm | 180ml | 0.423 | 0.709 | 0.060 | 73 |
| gbm | 375ml | 0.599 | 0.864 | -0.021 | 76 |
| gbm | 750ml | 0.763 | 0.840 | 0.081 | 51 |
| gbm | 90ml | 0.413 | 0.866 | 0.006 | 76 |
| gbm | Beer | 0.417 | 0.590 | -0.030 | 48 |
| gbm | Wine | 0.692 | 1.285 | -0.423 | 33 |
| holt_winters | 150ml | 0.426 | 0.820 | -0.169 | 24 |
| holt_winters | 180ml | 0.405 | 0.681 | 0.003 | 73 |
| holt_winters | 375ml | 0.587 | 0.840 | -0.127 | 76 |
| holt_winters | 750ml | 0.702 | 0.774 | -0.051 | 51 |
| holt_winters | 90ml | 0.366 | 0.795 | -0.164 | 76 |
| holt_winters | Beer | 0.416 | 0.589 | 0.146 | 48 |
| holt_winters | Wine | 0.806 | 1.505 | -0.570 | 33 |
| moving_average | 150ml | 0.484 | 0.933 | -0.071 | 24 |
| moving_average | 180ml | 0.430 | 0.724 | 0.027 | 73 |
| moving_average | 375ml | 0.627 | 0.895 | -0.072 | 76 |
| moving_average | 750ml | 0.694 | 0.764 | -0.017 | 51 |
| moving_average | 90ml | 0.367 | 0.792 | -0.116 | 76 |
| moving_average | Beer | 0.424 | 0.596 | -0.027 | 48 |
| moving_average | Wine | 0.781 | 1.447 | -0.486 | 33 |
| seasonal_naive | 150ml | 0.630 | 1.214 | 0.096 | 24 |
| seasonal_naive | 180ml | 0.550 | 0.910 | -0.049 | 73 |
| seasonal_naive | 375ml | 0.724 | 1.046 | -0.101 | 76 |
| seasonal_naive | 750ml | 0.846 | 0.955 | -0.077 | 51 |
| seasonal_naive | 90ml | 0.461 | 0.978 | -0.092 | 76 |
| seasonal_naive | Beer | 0.539 | 0.757 | 0.080 | 48 |
| seasonal_naive | Wine | 1.016 | 1.928 | -0.565 | 33 |
| selected_per_category | 150ml | 0.426 | 0.820 | -0.169 | 24 |
| selected_per_category | 180ml | 0.423 | 0.709 | 0.060 | 73 |
| selected_per_category | 375ml | 0.599 | 0.864 | -0.021 | 76 |
| selected_per_category | 750ml | 0.763 | 0.840 | 0.081 | 51 |
| selected_per_category | 90ml | 0.366 | 0.795 | -0.164 | 76 |
| selected_per_category | Beer | 0.417 | 0.590 | -0.030 | 48 |
| selected_per_category | Wine | 0.692 | 1.285 | -0.423 | 33 |
