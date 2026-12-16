# Equity Signal & Simulation Pipeline

An educational Python/C++ exercise that moves historical equity prices through a linear-regression model, a CSV handoff and a toy simulator. It does not demonstrate profitable trading or investable returns.

## Three pieces to review

| Stage | Source | Actual behavior |
| --- | --- | --- |
| Forecast generation | [Python predictor](python_al/predictor.py) | Fits a per-symbol model of the next row's close using the current close, then generates predictions on those fitted rows. |
| CSV handoff | [Sample predictions](predictions/AAPL_predictions.csv), [historical input](data/AAPL.csv) | `date` identifies the **input** row; the prediction is for the next row. |
| C++ simulation | [Trading engine](cpp_engine/trading_engine.cpp) | Starts with a fictional $10,000 and applies a fixed +1% when consecutive forecasts rise and -1% otherwise. It does not settle against realized market prices. |

## Quick, no-Python smoke test

From the repository root, use a C++17 compiler and **build from source** rather than running the checked-in Windows executable:

```sh
g++ -std=c++17 -O2 -Wall -Wextra cpp_engine/trading_engine.cpp -o /tmp/equity-simulation-demo
/tmp/equity-simulation-demo
```

Run from the root so the executable can read the committed `predictions/*.csv` files. The checked-in AAPL fixture contains 10,790 predictions and the rule above yields approximately **$2,646** of fictional capital. This is a fixture checksum in human-readable form, not an investment result.

## Regenerate forecasts and inspect diagnostics

From the root in a fresh Python environment, install `numpy pandas scikit-learn matplotlib`. Then run:

```sh
python python_al/predictor.py
python analysis/portfolio_metrics.py
python analysis/visualize.py
```

The predictor rewrites files under `predictions/`. The metrics script summarizes percentage changes in **forecasts**, pools them across symbols and prints their mean divided by standard deviation. Its “Sharpe Ratio” label is not an annualized trading-return statistic and is not computed from a portfolio ledger. The plotting script joins on the input date; its existing plots therefore do not establish correctly aligned next-session forecast accuracy.

## What a proper evaluation would require

1. Verify and parse dates, sort explicitly, and retain distinct input and target dates.
2. Fit only on past data with chronological holdout or walk-forward evaluation; compare with a last-close baseline.
3. If evaluating a strategy, record simulated executions using realized prices and stated fees, slippage and portfolio rules. Report predictive performance separately from simulated trading performance.

The included historical CSVs are described in the original project notes as Kaggle-sourced; the exact upstream dataset revision is not recorded here. The repository's [MIT License](LICENSE) applies to the project code, not automatically to datasets.
