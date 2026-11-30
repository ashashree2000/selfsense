# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-09-06 .. 2026-12-05 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 118 | 0.081 | 671.0 | 0.9132 | 354.2 | 45507.0 | 154 |
| forecast_sl90 | 34 | 0.0234 | 183.0 | 0.9763 | 434.0 | 56759.0 | 207 |
| forecast_sl95 | 26 | 0.0179 | 139.0 | 0.982 | 468.1 | 61715.0 | 211 |
| forecast_sl98 | 21 | 0.0144 | 103.0 | 0.9867 | 505.7 | 66720.0 | 210 |
