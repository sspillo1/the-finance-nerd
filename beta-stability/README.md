# Does my beta survive a change of dates?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sspillo1/the-finance-nerd/blob/main/beta-stability/beta_stability.ipynb)

Refits the three-factor model from the [factor model notebook](../factor-model/) over two date windows, then tests how far Apple's market beta moves.

**Article:** on [The Finance Nerd](https://thefinancenerd.co.uk/)

## Run it

Use the Colab button above, or run it on your own computer:

```bash
pip install -r requirements.txt notebook
jupyter notebook beta_stability.ipynb
```

Prices come from Yahoo Finance through `yfinance`, and the factors from [Kenneth French's data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html), so you need an internet connection.

## Results

Apple's betas in each window, with 95% ranges in brackets:

| Factor | 2020-2022 (755 days) | 2023-2025 (752 days) |
|---|---|---|
| Market (MKT) | 1.20 (1.13 to 1.26) | 1.13 (0.95 to 1.31) |
| Size (SMB) | -0.41 (-0.55 to -0.27) | -0.23 (-0.35 to -0.11) |
| Value (HML) | -0.38 (-0.44 to -0.32) | -0.20 (-0.33 to -0.07) |

One year at a time, the market beta runs from 0.81 (2024) to 1.35 (2025). Without April 2025, the 2023-2025 figure falls from 1.13 to 0.98.

Your figures may differ slightly if the source data is revised.

This is for education only and is not financial advice.
