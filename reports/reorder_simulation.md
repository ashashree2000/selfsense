# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-08-23 .. 2026-11-21 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 144 | 0.0989 | 919.0 | 0.8816 | 354.6 | 45640.0 | 150 |
| forecast_sl90 | 44 | 0.0302 | 234.0 | 0.9698 | 448.6 | 58952.0 | 205 |
| forecast_sl95 | 35 | 0.024 | 207.0 | 0.9733 | 483.9 | 63450.0 | 209 |
| forecast_sl98 | 32 | 0.022 | 192.0 | 0.9753 | 519.8 | 68859.0 | 209 |
