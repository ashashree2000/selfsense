# Data-quality checks (SYNTHETIC data, as of 2026-11-21)

Scored against the anomalies planted by the generator.

| check | planted | flagged | TP | precision | recall |
|---|---|---|---|---|---|
| duplicate_sale | 7 | 7 | 7 | 1.00 | 1.00 |
| credit_sale_no_name | 11 | 11 | 11 | 1.00 | 1.00 |
| sale_at_zero_stock | 14 | 14 | 14 | 1.00 | 1.00 |
| ledger_balance_mismatch | 11 | 11 | 11 | 1.00 | 1.00 |
| shrinkage | 2 | 2 | 2 | 1.00 | 1.00 |
| demand_spike | 9 | 15 | 4 | 0.27 | 0.44 |
| demand_drop | 6 | 7 | 1 | 0.14 | 0.17 |
