# Reorder policy simulation (SIMULATED on SYNTHETIC data)

Window 2026-08-30 .. 2026-11-28 (91 days, 16 products). True latent demand replayed; forecasts refreshed every 7 days using only past data.

| policy | stockout_product_days | stockout_rate | lost_units | fill_rate | avg_units_on_hand | avg_stock_value | orders_placed |
|---|---|---|---|---|---|---|---|
| fixed | 120 | 0.0824 | 670.0 | 0.9136 | 352.8 | 45282.0 | 150 |
| forecast_sl90 | 26 | 0.0179 | 128.0 | 0.9835 | 427.4 | 56603.0 | 209 |
| forecast_sl95 | 21 | 0.0144 | 126.0 | 0.9838 | 462.8 | 61497.0 | 207 |
| forecast_sl98 | 15 | 0.0103 | 87.0 | 0.9888 | 499.7 | 66552.0 | 210 |
