# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-09-27 .. 2026-12-26 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 147 | 0.101 | 772.0 | 0.9037 | 353.3 | 45290.0 | 160 |
| forecast_sl90 | 29 | 0.0199 | 140.0 | 0.9825 | 433.3 | 57160.0 | 214 |
| forecast_sl95 | 21 | 0.0144 | 90.0 | 0.9888 | 466.1 | 62299.0 | 217 |
| forecast_sl98 | 13 | 0.0089 | 74.0 | 0.9908 | 503.8 | 67787.0 | 218 |
