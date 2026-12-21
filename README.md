# Portfolio Construction with Regime-Gated Selective Prediction

Code and data for the paper by A. Bielskis and I. Belovas (Knowledge-Based Systems, under revision).

Six notebooks, run in order. Folders:

- `Initial stock data/` – the S&P 500 member list on 22 December 2022 (`sp500_members_2022.json`, from
  github.com/fja05680/sp500, the only input not made by the code), the downloaded prices
  (Yahoo Finance) and the 4-week T-bill rate (FRED, DTB4WK).
- `Final predictions/` – the saved predictions of all models.
- `Results/` – features, targets, states and all other results written by the notebooks. The daily
  value paths of the backtests (`backtest_paths*.parquet`, over 25 MB) are not included; notebook 4
  writes them.
- `figures/` – the figures of the paper.

The downloads and the model training are skipped when their files already exist, so running the
notebooks in order reproduces the paper from the saved data and predictions without training again.
Deleting `Final predictions/` makes notebook 2 train all models again (about 30 hours on a laptop CPU,
mostly for the LSTM).

## 1_Data.ipynb

### 1. Candidates and their prices
- `download` – downloads daily prices of a list of tickers from Yahoo Finance.

### 2. Choose the 40 stocks
- `return_correlations` – correlations of daily log returns between the candidates.
- `select_from` – picks the stocks by trading value with a limit on pairwise correlation and history length.

### 3. Name, sector and country
### 4. Prices of the 40 stocks
### 5. How stable is the selection?
### 6. When each stock starts trading
### 7. Correlations
- `pair_correlations` – all pairwise return correlations of a period.

### 8. Features
- `make_features` – the eight daily features of a stock.

### 9. Decision days and target
- `decision_days` – the decision days of the daily, weekly and monthly horizons.
- `make_targets` – the trade return from open to open and the up/down target for each decision day.
- `period_of` – labels a date as training, validation or test.

### 10. Regimes
- `fit_gmm` – fits the Gaussian mixture model and orders the states from calm to stressed.
- `predict_states` – assigns each day to a state.

## 2_Models.ipynb

- `set_seeds` – fixes all random seeds (42).

### 1. Training code
- `anchors_count` – number of extra anchor points in the input window.
- `config_name` – name of a model configuration.
- `all_configs` – all configurations of a model generation.
- `make_windows` – scaled input windows and targets for training and prediction.
- `train_xgb`, `train_knn`, `train_lstm` – train the XGBoost, k-NN and LSTM models.
- `predict_tabular`, `predict_lstm` – probability that the price goes up.
- `prediction_path` – file of one configuration's predictions.
- `run_config` – trains one configuration and saves its predictions.
- `combine` – joins the predictions of all configurations into one file.

### 2. Pooled models
### 3. Do the probabilities stay on the same scale?
- `threshold_transfer` – probability levels on validation and test for each configuration.

### 4. Per-stock models
- `run_config_per_stock` – trains one XGBoost or k-NN model per stock.
- `per_stock_predictions` – the per-stock predictions of a period.

### 5. Walk-forward

## 3_Forecast_quality.ipynb

### 1. The measures
- `newey_west_t` – t-statistic with Newey–West standard errors.
- `daily_ic` – daily rank correlation between probabilities and returns (information coefficient).
- `quality` – accuracy, balanced accuracy, AUC, Brier skill and IC of a set of predictions.

### 2. Summary by model and horizon
### 3. Risk-coverage
- `risk_coverage` – accuracy when only the most confident predictions are kept.

### 4. Reliability
### 5. Returns by probability decile
- `decile_returns` – average trade return in each probability decile.

### 6. Pooled against per-stock models
### 7. Quality in each regime

## 4_Backtests.ipynb

### 1. Settings
### 2. Engine
- `config_name` – name of a model configuration.
- `price_tables` – open, high, low and close prices as day × stock tables.
- `download_tbill` – downloads the T-bill rate from FRED.
- `cash_growth` – daily growth of cash at the T-bill rate.
- `fit_band` – per-stock buy threshold fitted on validation.
- `buy_signals` – buy signals from the fixed or the rolling quantile threshold.
- `gate_table` – which stock–state cells are open, from validation.
- `random_gate` – gate with the open cells shuffled.
- `add_regimes` – adds the state of each stock and day.
- `apply_gate` – keeps only the buy signals in open cells.
- `run` – the daily backtest: buys at the next open, holds up to K stocks, costs, cash, exit rules.
- `trend_filter` – the 200-day trend rule.
- `all_buy` – buy signals for every stock (1/N).
- `summary` – return, volatility, Sharpe ratio, drawdown and invested share of a backtest.
- `path_numbers`, `window_numbers` – return, Sharpe ratio and drawdown of a daily return series.
- `balanced_accuracy` – balanced accuracy of up/down calls.

### 3. Data
- `load` – reads a saved file.

### 4. Engine tests
- `check`, `plain`, `toy_bars`, `toy_signals`, `flat` – small hand-checked tests of the engine.

### 5. Backtests
- `rule_name` – name of a take-profit / stop-loss rule.
- `backtest_config` – all backtests of one model configuration.
- `run_backtests` – all backtests of the 2023–2026 or the 2008–2012 design.
- `overview` – summary of a group of portfolios.
- `backtest_tables` – main results, step-by-step decomposition, costs, exit rules and the risk–return figure.

### 6. Exposure controls
- `run_controls` – 1/N at the same invested share and random selections.

### 7. Gate analysis
- `gross_returns` – fast returns of many portfolios at once.
- `cell_flags` – the gate cell of each prediction.
- `run_gate_analysis` – gate against random gates, gate states, transfer to the test period and gate variants.

### 8. Walk-forward
- `year_end` – last day of a walk-forward year.
- `calendar_years` – return of each calendar year.

### 9. Robustness
- `sensitivity` – results by K, lookback, fusion, start year and model.

### 10. 200-day trend rule
### 11. Pooled gate check
- `run_pooled_gate` – gate fitted on all stocks together.

## 5_Statistics.ipynb

### 1. Helpers
- `config_name`, `price_tables`, `cash_growth`, `add_regimes`, `all_buy` – the same as in notebook 4.
- `run` – a shorter copy of the notebook 4 engine, used here only for 1/N.
- `stationary_counts` – stationary bootstrap resamples.
- `newey_west_t` – t-statistic with Newey–West standard errors.

### 2. Data and daily returns
- `load` – reads a saved file.
- `load_design` – daily returns of all portfolios of a design.

### 3. Confidence intervals
- `confidence_intervals` – bootstrap intervals for the Sharpe ratio and the excess over 1/N.

### 4. Permutation test
- `gross_totals` – fast returns of many shuffled portfolios.
- `permutation_test` – the portfolios against shuffled predictions.

### 5. Does validation predict the test period?
- `validation_correlation` – rank correlation of validation and test Sharpe ratios.

### 6. White's Reality Check and Hansen's SPA test
- `reality_check_spa` – both tests for a set of portfolios.
- `spa_table` – the tests by horizon and block length.

### 7. Deflated Sharpe ratio
- `deflated_sharpe` – deflated Sharpe ratio of a portfolio.
- `deflated_sharpe_table` – for the best and the validation-picked portfolios.

### 8. Probability of backtest overfitting
- `pbo` – probability of backtest overfitting.
- `pbo_table` – by horizon.

### 9. Gate on against gate off
- `gate_paired` – paired test of the gate.

### 10. Risk measures
- `risk_measures` – volatility, Sharpe and Sortino ratios.
- `risk_table` – by horizon, threshold and gate.

### 11. Run and save

## 6_Tables.ipynb

- `read` – reads a file from `Results/`.
- `show_table` – shows a table of the paper, numbered as in the paper.

Table 2 (the features) is a description and exists only in the paper.

## Running it

    python3.12 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab

The package versions used for the paper are in `requirements.txt`.
