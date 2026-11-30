# SelfSense

Demand forecasting, data-quality checks and reorder planning added to a retail point-of-sale web app.

**Live demo:** https://selfsense-ten.vercel.app (open the **Insights** tab)

This is a demo copy of a POS/inventory app I built for my family's shop. The production app is private and is not
part of this repo. All data here is synthetic, and the copy's cloud backup and sync features are turned off.

## What it does

- Generates a realistic synthetic sales history in the app's own data format
- Cleans and validates the data, rebuilding stock levels from the app's stock ledger
- Forecasts the next 14 days of sales per product and compares four models against a simple baseline
- Flags data problems such as duplicate sales, ledger errors and unexplained stock loss
- Suggests reorder quantities and tests them in a simulation against the shop's current rule
- Retrains every week on GitHub Actions and replaces the live model only if the new one is not worse

## How it works

```mermaid
flowchart LR
  A[Shop data<br/>synthetic] --> B[Pipeline<br/>clean + validate]
  B --> C[Forecasting<br/>backtest]
  B --> D[Data checks]
  C --> E[Reorder<br/>suggestions]
  C --> F[Model registry]
  C & D & E --> G[forecasts.json]
  G --> H[Insights tab<br/>in the app]
  G --> I[FastAPI]
```

The app has no backend, so the pipeline runs offline and publishes a single `forecasts.json` file that the app reads.
The FastAPI service serves the same results for other systems; the app doesn't need it.

## Results

<!-- RESULTS:START -->
Updated automatically by the weekly retraining job. Data up to 2026-12-05.

### Forecast error on the last 28 days (held out)

| Model | WAPE | vs baseline | MASE | 80% range coverage |
|---|---|---|---|---|
| Seasonal naive (baseline) | 69.1% | — | 1.06 | 82.6% |
| Moving average | 53.4% | -23% | 0.84 | 70.8% |
| Holt-Winters | 49.5% | -28% | 0.78 | 76.9% |
| Gradient boosting | 47.6% | -31% | 0.76 | 76.4% |

The live model uses the best model per category, chosen on the backtest (gradient boosting for 6, holt-winters for 1 of 7 categories): 50.1% WAPE.

On festival days, gradient boosting had 56.4% WAPE vs 59.2% for the baseline. All models still under-forecast festivals.

### Reorder simulation (91 days, simulated)

| Policy | Out-of-stock product-days | Lost sales (units) | Fill rate | Avg stock held (units) |
|---|---|---|---|---|
| Current fixed rule | 118 | 671 | 91.3% | 354 |
| Forecast-based, 90% service | 34 | 183 | 97.6% | 434 |
| Forecast-based, 95% service | 26 | 139 | 98.2% | 468 |
| Forecast-based, 98% service | 21 | 103 | 98.7% | 506 |

### Data checks (against problems planted in the synthetic data)

| Check | Planted | Flagged | Precision | Recall |
|---|---|---|---|---|
| Duplicate sale | 8 | 8 | 100.0% | 100.0% |
| Credit sale no name | 11 | 11 | 100.0% | 100.0% |
| Sale at zero stock | 14 | 14 | 100.0% | 100.0% |
| Ledger balance mismatch | 11 | 11 | 100.0% | 100.0% |
| Shrinkage | 3 | 3 | 100.0% | 100.0% |
| Demand spike | 9 | 15 | 26.7% | 44.4% |
| Demand drop | 6 | 7 | 14.3% | 16.7% |

### Model history

| Version | Holdout WAPE | Previous model, same days | Result |
|---|---|---|---|
| v20261107-f26f9a6 | 51.4% | 51.6% | replaced later |
| v20261114-0964121 | 47.4% | 47.6% | replaced later |
| v20261114-146a28d | 47.4% | 47.4% | replaced later |
| v20261121-22e2f6b | 51.3% | 50.4% | replaced later |
| v20261128-1a711f6 | 49.7% | 51.7% | live |
| v20261205-9212d53 | 50.1% | 46.5% | rejected |

Last week's live forecast error was 39.4% (holdout at training: 49.7%). Drift check: no drift detected.
<!-- RESULTS:END -->

## Design choices

- **Static file instead of a server.** The original app is built to run with no server and no running cost. A
  JSON file published by the weekly job keeps it that way.
- **Fair evaluation.** Models are chosen using a rolling backtest only. A final 28-day period is held back and scored
  once. Days when an item was out of stock are left out of scoring, because sales on those days don't show true
  demand.
- **Safe model updates.** A retrained model goes live only if its error on the latest holdout is within 2% of the
  current model's error on the same days.
- **Stock from the ledger.** Stock levels are rebuilt from the app's append-only stock ledger, which also makes
  ledger errors and shrinkage easy to detect.

## Run locally

```bash
pip install -r requirements-dev.txt
python -m mlops.retrain --as-of 2026-10-31   # full pipeline, about 2 minutes
pytest -q
python -m http.server -d app 8080            # then open http://localhost:8080
docker build -f api/Dockerfile -t selfsense-api . && docker run -p 8000:8000 selfsense-api
```

## Repo layout

```
app/           the web app, the Insights tab and published results
pipeline/      synthetic data generator and data cleaning
forecasting/   models and backtesting
quality/       data checks
inventory/     reorder policy and simulation
mlops/         weekly retraining, model registry, monitoring
api/           FastAPI service and Dockerfile
tests/         unit tests and browser tests
```

## Limitations

- Trained and tested on synthetic data only. Results on real shop data are likely to be weaker.
- Daily sales per product are small numbers, so product-level error stays high even for the best model.
- The rule-based data checks match how problems were planted in the synthetic data, so their perfect scores are
  expected. The spike and drop detector is weak.
- The reorder simulation ignores real-world limits such as minimum order sizes and cash flow.
- The weekly job advances a simulated calendar that ends in June 2027.

## License

MIT
