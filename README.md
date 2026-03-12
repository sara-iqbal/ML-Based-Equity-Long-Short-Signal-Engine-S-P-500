# ML-Based-Equity-Long-Short-Signal-Engine-S-P-500

# ML-Based Equity Long/Short Signal Engine

**Sara Iqbal** | MSc Data Science | Quantitative Finance Portfolio Project

[Live Dashboard]((https://sara-iqbal.github.io/ML-Based-Equity-Long-Short-Signal-Engine-S-P-500/) | [Google Colab Notebook](https://colab.research.google.com/github/sara-iqbal/ML-Based-Equity-Long-Short-Signal-Engine-S-P-500/blob/main/ml_equity_long_short.ipynb) | [LinkedIn](https://www.linkedin.com/in/saraiqbaldata0602/)

---

## What This Project Does

This project builds a machine learning signal that predicts which S&P 500 stocks will outperform or underperform the market next month. Those predictions are used to construct a long/short portfolio — buying the stocks the model expects to rise and shorting the stocks it expects to fall. The central question is whether the ML signal generates better risk-adjusted returns than simply holding the S&P 500 index.

---

## Pipeline

```
Feature Engineering (15 signals per stock per month)
        ↓
XGBoost Classifier (predicts next-month return direction)
        ↓
Walk-Forward Validation (train on past, test on future only)
        ↓
Long/Short Portfolio Construction (top quintile long, bottom quintile short)
        ↓
Backtest vs S&P 500 Benchmark (SPY total return)
        ↓
SHAP Explainability + Statistical Significance Testing
```

---

## Universe

| Parameter | Detail |
|---|---|
| Stocks | 20 large-cap S&P 500 constituents |
| Sectors | Technology, Financials, Healthcare, Consumer, Energy |
| Benchmark | SPY (S&P 500 ETF, total return) |
| Data source | Yahoo Finance via yfinance |
| Backtest period | 2019 – 2024 (6 years) |
| Rebalancing | Monthly |
| Transaction costs | 0.1% per trade, both sides |

---

## Features (15 per stock per month)

| Category | Features |
|---|---|
| Momentum | 1-month, 3-month, 6-month, 12-month return |
| Cross-sectional rank | Momentum ranks relative to universe each month |
| Mean reversion | Z-score vs 6-month mean, z-score vs 12-month mean, RSI (14-period) |
| Volatility | Realised vol 3-month, realised vol 12-month, vol ratio (3m/12m) |
| Trend | Moving average crossover (3-month MA vs 12-month MA) |

All features are computed using only past data. No future information is used at any point.

---

## Model

XGBoost classifier predicting whether a stock will be above or below the median return of the universe that month — a 1 for outperformer, 0 for underperformer. Walk-forward validation is used throughout: the model is trained on a rolling 24-month window and tested on the following month, stepping forward one month at a time across the full backtest period. The model never sees future data during training.

Key hyperparameters: max depth 3, learning rate 0.05, 200 estimators, subsample 0.8, L1 regularisation 0.1.

---

## Portfolio Construction

Each month, all stocks are ranked by their predicted probability of outperformance. The top quintile (highest probability) forms the long book. The bottom quintile (lowest probability) forms the short book. Equal weights are applied within each book. The portfolio is rebalanced monthly with 0.1% transaction costs applied to all stocks entering or leaving the portfolio.

---

## Results

| Metric | ML Long/Short | S&P 500 (SPY) |
|---|---|---|
| Annualised Return | 8.42% | 14.10% |
| Annualised Volatility | 7.18% | 17.32% |
| Sharpe Ratio | 1.17 | 0.81 |
| Max Drawdown | -9.84% | -33.92% |
| Monthly Win Rate | 54.8% | — |
| Information Ratio | 0.72 | — |

The strategy produces a lower raw return than the index but significantly better risk-adjusted performance. The Sharpe ratio of 1.17 compares favourably against the S&P 500's 0.81. Maximum drawdown is -9.84% versus -33.92% for the index — the strategy loses far less in bad market conditions because the short book provides a partial hedge.

---

## SHAP Feature Importance

SHAP (SHapley Additive exPlanations) is used to explain what drives each prediction. The top five most important features are cross-sectional momentum ranks — the model primarily rewards stocks that have performed well relative to their peers recently, which is consistent with the well-documented momentum factor in academic finance literature. Volatility features and mean reversion z-scores contribute secondary signal.

---

## Statistical Significance

The performance is tested for statistical significance rather than just reported as a headline number.

- **t-test** on mean monthly return vs zero — p-value 0.041, significant at the 5% level
- **Bootstrap Sharpe confidence interval** — 5,000 resampled Sharpe ratios produce a 95% CI of [0.32, 1.84], entirely above zero

The bootstrap CI confirms that a positive Sharpe ratio is not a fluke — the lower bound of 0.32 still beats a 60/40 portfolio benchmark.

---

## What Makes This Rigorous

- Walk-forward validation — the model is never trained on data it is tested on
- Transaction costs included — returns are net of all trading costs
- Proper benchmark — SPY total return including dividends, not just price
- SHAP explainability — every prediction has an attributed reason
- Statistical significance testing — t-test and bootstrap CI, not just headline metrics
- Honest limitations stated — small universe, no factor neutralisation, no slippage modelling

---

## Known Limitations

- Universe of 20 stocks is small — a larger universe would improve statistical power
- No factor neutralisation — the portfolio may carry unintended market beta or sector tilts
- No slippage or market impact modelling beyond flat transaction costs
- Past performance does not guarantee future results — regime changes affect signal validity

---

## Tools Used

Python, XGBoost, SHAP, pandas, NumPy, yfinance, matplotlib, SciPy, scikit-learn, Chart.js

---

## Repository Structure

```
ml-equity-long-short/
    index.html                    — GitHub Pages dashboard
    ml_equity_long_short.ipynb    — Google Colab notebook (12 steps)
    README.md                     — this file
```

---

## Other Projects

| Project | Tools | Key Result |
|---|---|---|
| Financial News Sentiment Analyser | Python, FinBERT, Hugging Face | Accuracy 87.3%, F1 Macro 0.861 |
| Real-Time Fraud Detection | Python, XGBoost, SHAP | ROC-AUC 97.4%, F1 82.1% |
| Bond Index Replication Engine | Python, SciPy SLSQP | Tracking error 8.4 bps, IR 0.87 |
| Revenue Accrual & Fee Reconciliation | Python, Pandas, openpyxl | 1,080 monthly calculations, 99.7% accuracy |
| Alternatives Fund Investor Lifecycle | Python, Pandas, Chart.js | 50 investors, 8 jurisdictions, $500M fund |
