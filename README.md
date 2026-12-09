# Portfolio-Analysis: 5 Stocks vs. the S&P 500

This project analyzes an equal-weight portfolio of five stocks from five different sectors (AMD, AMZN, COST, JPM, PFE) and compares it to the S&P 500 from December 2023 to November 2026. I measured each stock's annual return and volatility, built an equal-weight portfolio, and tested whether it beat the market and how much risk it took. 

## Tools
Python, pandas, yfinance, matplotlib, Google Colab

## How to Run
Open `portfolio_analysis.ipynb` in Google Colab and select **Runtime → Run all**. The notebook installs yfinance and downloads the price data automatically.

## Results

![Growth of $1](growth_chart.png)

![Return vs. Volatility](Return_vs_Volatility_Chart.png)

## Key Findings
- $1 invested in the portfolio on 12/01/2023 grew to $2.28 by 11/30/2026 (+127.8%), compared to $1.60 for the S&P 500 (+59.9%).
- The portfolio was more volatile than the market: 20.09% annual volatility vs. 15.69% for the S&P 500.
- Diversification lowered risk. The five stocks averaged about 32.6% volatility, but the portfolio's volatility was only 20.09% because the stocks don't all move up and down on the same days.
- JPMorgan gave the most return per unit of risk (about 1.24), while Pfizer gave the least (about 0.38). AMD had the highest return but also the biggest swings.

## Limitations
- Hindsight bias: I chose well-known companies, which often become well known because they performed well. This may make the portfolio look better than a random selection would.
- Daily rebalancing: The model resets each stock to 20% every day, which real investors don't do. Past performance also does not predict future results.

## What I Learned
- How to download and clean real market data with yfinance and pandas
- How to calculate and annualize returns and volatility, and why volatility scales with the square root of time
- How diversification lowers risk: my portfolio was less volatile than the average of its stocks
- To sanity-check results: an early version said the S&P 500 was my riskiest investment, which led me to a bug
- To make code reproducible by locking fixed dates and running every cell in order
