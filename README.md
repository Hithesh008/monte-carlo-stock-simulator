# Monte Carlo Stock Simulator

Simulates future stock prices and backtests the predicted ranges.

## Methods
Normal (GBM), bootstrap and GARCH(1,1), with 95% VaR and Expected Shortfall for the first two.

## Results (backtest coverage, target 90%)
| Stock | Normal | Bootstrap | GARCH |
|---|---|---|---|
| Reliance | 90.3% | 89.2% | 88.2% |
| TCS | 90.3% | 90.3% | 87.1% |
| HDFC Bank | 83.9% | 83.9% | 84.9% |
| Infosys | 89.2% | 90.3% | 88.2% |

## Limitations
Only 21-day ranges were backtested, not the one-year forecast.

## How to run
Install numpy, pandas, matplotlib, yfinance and arch, then run all cells.
