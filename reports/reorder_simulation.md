# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-09-13 .. 2026-12-12 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 146 | 0.1003 | 811.0 | 0.897 | 352.1 | 45784.0 | 154 |
| forecast_sl90 | 36 | 0.0247 | 187.0 | 0.9763 | 428.3 | 56675.0 | 215 |
| forecast_sl95 | 27 | 0.0185 | 152.0 | 0.9807 | 459.1 | 61326.0 | 213 |
| forecast_sl98 | 25 | 0.0172 | 133.0 | 0.9831 | 496.9 | 66581.0 | 213 |
