# Algorithmic Trading Strategies: Cointegration & Trend Following

Development and out-of-sample evaluation of two crypto trading strategies — a high-frequency
**cointegration** (statistical arbitrage) portfolio and a daily **trend-following** portfolio —
with realistic transaction-cost modelling, cost-aware position sizing, and risk management.

## Overview

Two strategies are built on Binance HLOCV data for a crypto universe (BTC, ETH, ADA, DOGE, XRP
against USDT), each at the frequency that suits it best:

- **Cointegration** runs on 3 months of **1-minute** data — it profits from short-lived,
  mean-reverting deviations, which appear at high frequency.
- **Trend following** runs on 4 years of **daily** data — it captures sustained directional
  momentum, which develops over longer horizons.

Both strategies are sized with cost-aware Mean-Variance Optimisation, constrained for
concentration, liquidity and turnover, and stress-tested against a range of slippage
assumptions. The risk-free rate is sourced from FRED for excess-return calculations.

## Strategies

### Cointegration (1-minute)

- Pair selection via the Engle–Granger two-step test across all asset pairs; three significant
  pairs identified (the least liquid ones, consistent with mean reversion favouring illiquid assets).
- Spread built from an OLS hedge ratio on log prices; half-life estimated with an
  Ornstein–Uhlenbeck process rather than a tuned lookback.
- Entry/exit from rolling z-scores of the spread (enter at |z| > 2, exit at z = 0).
- Cost-aware MVO with an L2 turnover penalty, 5% per-position cap, 1% ADV trade cap, and a
  $100k gross-exposure cap.

### Trend following (daily)

- Suitability assessed via Hurst exponent, return skewness and autocorrelation; the signal
  leans on the strong positive return skewness of the alt-coins.
- Blended fast (8/21) and slow (21/55) MACD, normalised by price and volatility, bounded with a
  tanh transform; a one-period lag prevents lookahead bias.
- MVO against a 60-day EWMA covariance, 20% volatility targeting, a 5% rebalance buffer, and a
  $100k gross-exposure cap.

### Transaction costs

Costs are modelled with the **Roll model** (inferring the spread from negative autocovariance
of price changes), with the **Abdi–Ranaldo (2017)** estimator as a fallback where the Roll
assumption is violated. Estimates are made strictly in-sample to avoid leakage.

## Selected results (out-of-sample)

- **Cointegration** stayed profitable but is highly cost-sensitive — it breaks even around 7 bps
  of slippage. Its very high OOS Sharpe reflects a short 40-day test window, and bootstrapping
  showed the result was not statistically significant.
- **Trend following** is far more cost-resilient (still profitable past ~23 bps, thanks to the
  rebalance buffer), with an OOS Sharpe of ~0.33 reflecting regime dependence, and a net
  return of ~136% over the full period.

See the report for full performance tables, equity curves and drawdowns.

## Repository structure

```
.
├── cointegration_strategy_1min.ipynb        # high-frequency cointegration strategy
├── trend_following_strategy_daily.ipynb     # daily trend-following strategy
├── algo_trading_strategies_report.pdf       # written report
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Note on environment:** the notebooks were developed in **Google Colab** and cache the cleaned
market data as Parquet files to a Google Drive folder. To run them locally you'll need to remove
the `from google.colab import drive` / `drive.mount(...)` cells and point the `DRIVE_PATH`
variable at a local folder instead.

### Data

- **Binance** HLOCV (klines) via `python-binance` — public market data, no API key required.
- **FRED** risk-free rate (`DFF`) via `pandas-datareader` — no API key required.

## Running

```bash
jupyter notebook cointegration_strategy_1min.ipynb
# or
jupyter notebook trend_following_strategy_daily.ipynb
```

## Disclaimer

This is a research/educational project. Nothing here is financial advice, and past backtested
performance is not indicative of future results.
