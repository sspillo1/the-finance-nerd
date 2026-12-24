# A Black-Litterman model in Python

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/black-litterman/black_litterman.ipynb)

Blends market-implied returns with two personal views, and shows how the portfolio weights move.

**Article:** https://thefinancenerd.co.uk/2025/07/10/how-to-build-a-black-litterman-model-in-python-without-losing-your-mind/

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook black_litterman.ipynb
```

The volatilities, correlation and market values are illustrative inputs written in the code, so no data is downloaded.

## Results

| Stock | Market | Black-Litterman |
|---|---|---|
| AAPL | 31.3% | 59.5% |
| MSFT | 26.0% | 22.3% |
| GOOG | 18.8% | -16.7% |
| AMZN | 14.6% | 12.5% |
| TSLA | 9.4% | 22.3% |

The negative GOOG weight is a short position.

This is for education only and is not financial advice.
