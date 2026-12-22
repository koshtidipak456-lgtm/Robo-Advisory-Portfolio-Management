# Robo Advisory and Portfolio Management Using Python

## 1. Project Overview

This project develops a Python-based robo advisory framework for investment portfolio construction, investor risk profiling, financial performance analysis and portfolio rebalancing.

The project uses five years of historical market data from Yahoo Finance for selected Indian equities and exchange-traded funds (ETFs).

It demonstrates how financial analytics can support portfolio allocation according to different investor risk profiles.

## 2. Project Objectives

- Automatically collect historical financial market data.
- Calculate asset returns and annualized volatility.
- Analyze asset correlation and diversification.
- Identify different investor risk profiles.
- Construct portfolios according to investor preferences.
- Evaluate portfolio risk and return.
- Calculate the Sharpe Ratio.
- Perform portfolio rebalancing analysis.
- Generate financial and managerial insights.

## 3. Investment Universe

### Equity Investments

| Company | Yahoo Finance Ticker |
|---|---|
| Reliance Industries | RELIANCE.NS |
| Tata Consultancy Services | TCS.NS |
| HDFC Bank | HDFCBANK.NS |
| ITC | ITC.NS |
| Larsen & Toubro | LT.NS |

### ETF Investments

| Asset | Yahoo Finance Ticker |
|---|---|
| Gold ETF | GOLDBEES.NS |
| Liquid ETF | LIQUIDBEES.NS |

## 4. Dataset Information

- **Source:** Yahoo Finance
- **Historical Period:** 5 Years
- **Frequency:** Daily
- **Data Collection:** Automatic
- **Python Library:** yfinance
- **Asset Classes:** Equity, Gold ETF and Liquid ETF

## 5. Investor Risk Profiles

| Client | Risk Profile | Investment Preference |
|---|---|---|
| Client A | Aggressive | Higher equity exposure |
| Client B | Moderate | Balanced asset allocation |
| Client C | Conservative | Capital protection and lower equity exposure |

## 6. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- yfinance
- Jupyter Notebook
- IPython
- Zipfile

## 7. Project Workflow

1. Import required libraries.
2. Download historical market data.
3. Prepare and validate asset prices.
4. Calculate daily returns.
5. Calculate annualized returns and volatility.
6. Analyze asset correlations.
7. Identify investor risk profiles.
8. Construct three investment portfolios.
9. Calculate portfolio performance metrics.
10. Compare portfolio Sharpe Ratios.
11. Perform six-month portfolio rebalancing analysis.
12. Generate managerial insights.
13. Export results, charts and financial datasets.

## 8. Financial Metrics

| Metric | Purpose |
|---|---|
| Daily Return | Measures daily asset performance |
| Annualized Return | Estimates annual asset returns |
| Annualized Volatility | Measures investment risk |
| CAGR | Measures compounded annual growth |
| Correlation | Measures relationships between assets |
| Sharpe Ratio | Measures risk-adjusted performance |
| Portfolio Exposure | Measures allocation across asset classes |

## 9. Portfolio Analysis

The project constructs three portfolios for aggressive, moderate and conservative investors.

Portfolio performance is evaluated using expected returns, volatility, asset allocation and the Sharpe Ratio.

A 6% annual risk-free rate is used as a modeling assumption.

## 10. Portfolio Rebalancing

The project demonstrates portfolio rebalancing using an initial investment of INR 1,000,000.

Approximately six months of historical returns are used to evaluate changes in portfolio allocation and calculate illustrative rebalancing transactions.

## 11. Visualizations

- Asset Correlation Heatmap
- Normalized Asset Price Comparison
- Portfolio Risk and Return Analysis
- Portfolio Allocation Analysis
- Portfolio Performance Comparison

## 12. Project Outputs

- Historical adjusted closing prices
- Daily returns
- Asset performance summary
- Correlation matrix
- Portfolio weights
- Asset class exposure
- Portfolio performance metrics
- Rebalancing transactions
- Financial charts
- Compressed project output archive

## 13. Business Applications

- Digital wealth management
- Automated investment advisory
- Investor risk profiling
- Portfolio construction
- Asset allocation
- Portfolio risk management
- Investment performance monitoring
- Portfolio rebalancing

## 14. Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Robo-Advisory-Portfolio-Management.git
cd Robo-Advisory-Portfolio-Management
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and execute all cells in sequence.

An internet connection is required to download historical market data.

## 15. Limitations

- Historical returns do not guarantee future performance.
- Risk profiles and portfolio allocations are illustrative.
- The risk-free rate is an assumed value.
- The project is intended for educational purposes.
- Real-world investment decisions require additional suitability and risk assessment.

## 16. Conclusion

This project demonstrates how Python-based financial analytics can support automated portfolio construction, investor risk profiling and portfolio rebalancing.

It provides a practical foundation for understanding the application of FinTech in wealth management.

