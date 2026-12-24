# Pairs trading: does a good pair stay a good pair?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/pairs-trading/pairs_trading.ipynb)

Builds a pairs trade on Coca-Cola and PepsiCo, checks how often cointegration survives into the next year, then tests the classic distance strategy on 28 Dow stocks from 2010 to 2025.

**Article:** [Pairs Trading in Python: Does a Good Pair Stay a Good Pair?](https://thefinancenerd.co.uk/2026/12/24/pairs-trading-in-python-does-a-good-pair-stay-a-good-pair/)

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook pairs_trading.ipynb
```

Prices come from Yahoo Finance through `yfinance`, so you need an internet connection. The whole notebook takes a few minutes, mostly for the cointegration tests.

## Results

| Test | Result |
|---|---|
| Coca-Cola and PepsiCo, rule fixed in 2015 | Seven winning trades, then one down 58.7% and still open at the end of 2025 |
| Pairs that pass a cointegration test, then pass again the next year | 4.7% (7.4% for pairs that had failed) |
| Closest 20 of 378 Dow pairs, 2010-2025, after 0.05% per order | -2.9% a year |
| Closest 20 of 300 utility pairs, same rule and costs | -0.6% a year |

Your figures may differ slightly if the source data is revised.

This is for education only and is not financial advice.
