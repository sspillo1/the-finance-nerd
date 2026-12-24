# A Fama-French factor model in Python

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/factor-model/factor_model.ipynb)

Shows how the Fama-French factors are built, rebuilds the size and value factors from their six building-block portfolios, then uses them to explain Apple's daily returns and the risk of a five-stock portfolio.

**Article:** https://thefinancenerd.co.uk/2025/07/10/how-to-build-a-factor-model-in-python/

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook factor_model.ipynb
```

Prices come from Yahoo Finance through `yfinance`, and the factors from [Kenneth French's data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html), so you need an internet connection.

## Results

Apple, 2020 to 2022, 755 trading days:

| Factor | Beta |
|---|---|
| Market (MKT) | 1.20 |
| Size (SMB) | -0.41 |
| Value (HML) | -0.38 |

R-squared is 0.742.

- The rebuilt size and value factors match the published ones to within 0.01 percentage points on all 26,360 days from July 1926 to October 2026.
- Adding profitability, investment and momentum raises adjusted R-squared from 0.741 to 0.800 and moves the value beta from -0.38 to -0.79.
- For five large tech stocks in equal weights, the three factors account for 83% of the variance.

Your figures may differ slightly if the source data is revised.

This is for education only and is not financial advice.
