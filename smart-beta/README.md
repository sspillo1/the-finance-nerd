# Smart beta: is it still smart?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/smart-beta/smart_beta.ipynb)

Builds five smart beta rules on 49 US industries, compares them with a cap-weighted index from 1970 to 2025, splits the history at 2005, then checks individual stocks and six real funds.

Code for the article on [The Finance Nerd](https://thefinancenerd.co.uk/).

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook smart_beta.ipynb
```

Industry and factor data come from [Kenneth French's data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) and fund prices from Yahoo Finance through `yfinance`, so you need an internet connection. The whole notebook takes about a minute.

## Results

Gap to the cap-weighted portfolio in percentage points a year, after costs of 0.10% per dollar traded:

| Rule | 1970 to 2004 | 2005 to 2025 |
|---|---|---|
| Equal weight | +0.6 | 0.0 |
| Fundamental (book value) | +0.7 | -0.7 |
| Momentum | +4.9 | +1.4 |
| Low volatility | +0.8 | -0.5 |
| Minimum variance | +0.4 | -2.1 |

Your figures may differ slightly if the source data is revised.

This is for education only and is not financial advice.
