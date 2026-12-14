# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-09-20 .. 2026-12-19 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 136 | 0.0934 | 834.0 | 0.8945 | 353.1 | 45817.0 | 159 |
| forecast_sl90 | 30 | 0.0206 | 206.0 | 0.9739 | 441.7 | 57794.0 | 213 |
| forecast_sl95 | 25 | 0.0172 | 170.0 | 0.9785 | 476.0 | 62789.0 | 215 |
| forecast_sl98 | 22 | 0.0151 | 151.0 | 0.9809 | 510.2 | 68047.0 | 214 |
