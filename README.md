# Markowitz Portfolio Optimization (Python)

Implemented mean-variance portfolio optimization using ETF data in Python.

## What I built
- Historical data pipeline (`yfinance`, `pandas`, `numpy`)
- Expected returns vector and covariance matrix
- Minimum-variance and maximum-Sharpe portfolios
- Efficient frontier visualization
- Concentration constraint analysis (40% max-weight cap)
- Out-of-sample backtest (train/test split)

## Key result
Adding a 40% max-weight cap reduced concentration risk and volatility substantially, with only a modest decline in Sharpe ratio.

## Project files
- `markowitz_project.ipynb`
- `efficient_frontier.png`
- `backtest_cumulative_returns.png`
- `weights_comparison.csv`
- `metrics_comparison.csv`
