# Moving Average Crossover Backtest on SET50 Stocks

Backtest of a simple trend-following strategy (50-day MA vs. 200-day MA) on 8 SET50 stocks, compared with buy-and-hold, including transaction costs and an out-of-sample test.

> Educational project. Not investment advice. Past performance does not guarantee future results.

## Question

Does a moving average crossover strategy beat buy-and-hold on Thai large-cap stocks after transaction costs, and do parameters chosen on past data still work on unseen data?

## Data

- Source: Yahoo Finance via `yfinance` (adjusted close prices)
- Stocks: ADVANC, AOT, BDMS, CPALL, CPN, KBANK, PTT, SCC (all `.BK`)
- Period: data downloaded from 2015-01-01 to 2026-12-01; the first 200 trading days are used to warm up the slow MA and are excluded from results
- Train period: up to 2022-12-31 | Test period: 2023-01-01 to 2026-12-01

## Method

1. **Signal:** hold the stock (1) when the fast MA is above the slow MA, otherwise hold cash (0). Long-only, no shorting.
2. **No look-ahead bias:** the signal is shifted by one day (`shift(1)`), so a signal computed from today's close is only traded tomorrow.
3. **Transaction cost:** 0.2% per buy or sell (assumed value, excludes slippage and taxes).
4. **Cash:** days out of the market earn 0% return.
5. **Parameter selection:** grid search over fast = {10, 20, 50} and slow = {100, 150, 200}, selected by average Sharpe ratio on the **train** period only.
6. **Evaluation:** chosen parameters are tested on the **test** period and compared with the default (50, 200).
7. **Metrics:** total return, annualized return (mean daily return x 252), volatility, Sharpe ratio (risk-free rate = 2%), maximum drawdown. Strategy and buy-and-hold are measured over the same dates.

## Results

### Full period, default parameters (50/200 MA)

| Stock | Strategy | Total return | Ann. return | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|---|---|
| ADVANC | MA crossover | 104.6% | 8.1% | 16.5% | 0.368 | -21.4% |
| ADVANC | Buy & hold | 135.3% | 10.6% | 22.8% | 0.378 | -44.0% |
| AOT | MA crossover | 119.3% | 9.0% | 18.5% | 0.381 | -38.2% |
| AOT | Buy & hold | 112.7% | 11.0% | 28.1% | 0.320 | -65.1% |
| BDMS | MA crossover | -17.5% | -0.4% | 16.4% | -0.149 | -44.4% |
| BDMS | Buy & hold | 40.1% | 5.9% | 23.4% | 0.166 | -41.2% |
| CPALL | MA crossover | -16.3% | -0.6% | 14.7% | -0.175 | -47.2% |
| CPALL | Buy & hold | 25.1% | 4.6% | 22.6% | 0.117 | -48.5% |
| CPN | MA crossover | 50.1% | 5.5% | 18.6% | 0.190 | -36.8% |
| CPN | Buy & hold | 76.6% | 9.5% | 29.0% | 0.259 | -60.9% |
| KBANK | MA crossover | 52.8% | 5.4% | 17.1% | 0.201 | -48.1% |
| KBANK | Buy & hold | 119.3% | 11.1% | 27.3% | 0.332 | -68.1% |
| PTT | MA crossover | 76.7% | 6.6% | 15.7% | 0.290 | -41.1% |
| PTT | Buy & hold | 131.6% | 11.3% | 26.0% | 0.357 | -52.2% |
| SCC | MA crossover | 20.5% | 2.9% | 15.1% | 0.059 | -35.0% |
| SCC | Buy & hold | -25.8% | 0.3% | 24.9% | -0.068 | -70.2% |

### Summary across the 8 stocks

| | MA crossover | Buy & hold |
|---|---|---|
| Average Sharpe | 0.146 | 0.233 |
| Average annualized return | 4.6% | 8.0% |
| Average volatility | 16.6% | 25.5% |
| Average max drawdown | -39.0% | -56.3% |
| Stocks with higher Sharpe | 2 of 8 (AOT, SCC) | 6 of 8 |
| Stocks with smaller max drawdown | 7 of 8 (all except BDMS) | 1 of 8 |

### Train/test (parameter selection)

| | Fast/Slow | Avg. Sharpe (train) | Avg. Sharpe (test) |
|---|---|---|---|
| Best on train | 10/200 | 0.112 | 0.058 |
| Default | 50/200 | 0.077 | 0.204 |

![Growth of 1 baht](images/ma_vs_buyhold.png)

## Findings

- **The strategy reduced risk but not return.** Volatility fell for all 8 stocks (average 16.6% vs. 25.5%), and max drawdown was smaller for 7 of 8 (average -39% vs. -56%). However, it had a lower total return for 6 of 8 stocks and a lower average Sharpe ratio (0.146 vs. 0.233).
- **It beat buy-and-hold on Sharpe in only 2 of 8 stocks (AOT and SCC).** The largest benefits came in stocks with deep, prolonged declines (SCC: -70% drawdown reduced to -35%; AOT: -65% to -38%). For ADVANC the Sharpe ratios were nearly equal (0.368 vs. 0.378) while the drawdown was halved.
- **Two stocks lost money with the strategy (BDMS and CPALL)** while buy-and-hold was positive. A likely explanation is repeated false signals in sideways markets, where the strategy buys late and sells late and pays transaction costs, but this was not tested here (a follow-up would count trades and time in market per stock).
- Part of the lower return is simply time spent in cash earning 0%, so the strategy behaves partly like a lower-exposure version of the stock rather than a source of extra return.
- **Parameters tuned on the train period did not generalize.** The grid search picked fast/slow = 10/200, which had an average Sharpe of 0.112 on the train period versus 0.077 for the default 50/200. On the unseen test period the ranking reversed: 10/200 fell to 0.058, while the untuned default rose to 0.204. The train advantage was small (0.035), so the selected parameters were not clearly better to begin with, and the reversal is consistent with overfitting to the train period. A possible contributing factor is that a 10-day fast MA trades more often and pays more transaction costs, but this was not tested. The test period is short (about 4 years) and the result is an average over only 8 correlated stocks, so it shows that optimizing parameters did not help here, not that 50/200 is better in general.

## Limitations

- **Survivorship bias:** stocks are picked from the current SET50 list, so companies that dropped out are not included.
- **Assumed costs:** 0.2% per trade is an assumption and excludes slippage and taxes.
- **Cash earns 0%:** this disadvantages the strategy relative to holding a risk-free asset while out of the market.
- **Small, correlated sample:** 8 stocks from the same market are not independent observations, so the "2 of 8" and "7 of 8" counts should not be over-interpreted.
- **Single historical period:** results may not hold in other market regimes.
- **Parameter overfitting risk:** the train/test split and small grid reduce it but do not remove it. The full-period table uses the default 50/200 parameters, which were not tuned.
- **Annualized return** is the mean daily return x 252 (arithmetic), so it can differ from the compounded total return (e.g. SCC buy-and-hold).

## How to run

```bash
git clone https://github.com/rattanan-maker/set50-ma-backtest.git
cd set50-ma-backtest
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Project structure

```
set50-ma-backtest/
├── README.md
├── requirements.txt
├── notebook.ipynb
└── images/
    └── ma_vs_buyhold.png
```

## Tools

Python, pandas, numpy, matplotlib, yfinance

## Author

Rattanan Prabtong, Statistics, Thammasat University
GitHub: [rattanan-maker](https://github.com/rattanan-maker)
