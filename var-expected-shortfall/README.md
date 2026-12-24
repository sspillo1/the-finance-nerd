# Portfolio risk in Python: VaR and Expected Shortfall

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/var-expected-shortfall/var_expected_shortfall.ipynb)

Historical VaR, normal VaR and Expected Shortfall for a five-stock portfolio, with a rolling backtest.

**Article:** https://thefinancenerd.co.uk/2026/12/24/how-to-measure-portfolio-risk-in-python-var-and-expected-shortfall/

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook var_expected_shortfall.ipynb
```

Prices come from Yahoo Finance through `yfinance`, so you need an internet connection.

## Results

With $10,000 in equal weights of AAPL, MSFT, GOOG, AMZN and TSLA, 2,010 daily returns from January 2018 to December 2025:

| Measure | 95% | 99% |
|---|---|---|
| Historical VaR | $307 | $479 |
| Normal VaR | $297 | $425 |
| Expected Shortfall | $428 | $634 |

In the 95% backtest with a 250-day window, the loss was bigger than the VaR on 96 of 1,760 days (5.5%).

Your figures may differ slightly if the source data is revised.

This is for education only and is not financial advice.
