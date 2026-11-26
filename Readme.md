# S&P 500 Stock Performance: Statistical and Time-Series Analysis

## 1. Project Overview

This project investigates the historical stock performance of five selected S&P 500 companies from 2014 to 2017.

The analysis uses statistical methods and time-series techniques to study stock returns, volatility, trading volume, and relationships between selected stocks.

## 2. Research Objectives

- Compare the average daily returns of five selected stocks.
- Identify stocks with the highest and lowest volatility.
- Investigate the relationship between trading volume and daily returns.
- Examine correlations between stock returns and volatility.
- Test whether return distributions differ across the selected stocks.

## 3. Dataset Description

The project uses the **S&P 500 Stock Prices 2014–2017** dataset.

- Total records: 497,472
- Total stock symbols: 505
- Date range: January 2014 – December 2017
- Selected stocks: AAPL, AMZN, JNJ, JPM, MSFT

The dataset contains the following columns:

- Symbol
- Date
- Open
- High
- Low
- Close
- Volume

## 4. Analysis Performed

### Exploratory Data Analysis
- Dataset inspection and data cleaning.
- Missing-value analysis.
- Closing-price trends.
- Daily-return distributions and boxplots.

### Descriptive Statistics
- Mean and standard deviation.
- Skewness and kurtosis.
- Comparison of stock performance and volatility.

### Hypothesis Testing
- One-sample t-test to examine whether mean daily returns differ from zero.
- Pearson correlation test to examine the relationship between trading volume and daily returns.
- Kruskal–Wallis test to compare return distributions across selected stocks.

### Time-Series Analysis
- Daily closing-price and return trends.
- 20-day rolling mean.
- 20-day rolling volatility.
- Seasonal decomposition of AAPL closing prices.
- Autocorrelation analysis.

### Correlation Analysis
- Correlation between daily returns of selected stocks.
- Relationship between trading volume and daily returns.
- Correlation between rolling volatility measures.

## 5. Key Findings

- Amazon (AMZN) recorded the highest average daily return and the highest return volatility.
- Johnson & Johnson (JNJ) showed the lowest average daily return and the lowest volatility.
- MSFT and AMZN had statistically significant mean daily returns at the 5% significance level.
- Trading volume showed very weak relationships with daily returns across the selected stocks.
- Daily returns were positively correlated across all five stocks.
- Rolling volatility showed stronger positive correlations than daily returns, indicating that volatility tended to move together across stocks.
- The Kruskal–Wallis test did not find sufficient evidence of differences in return distributions across the selected stocks.

## 6. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Plotly
- Jupyter Notebook

## 7. Project Structure

```text
SP500-Stock-Analysis/
│
├── data/
│   └── S&P 500 Stock Prices 2014-2017.csv
│
├── notebooks/
│   └── WEEK6_DATASCIENCE.ipynb
│
├── visualizations/
│   └── Project charts and figures
│
├── reports/
│   └── SP500_Statistical_Analysis_Report.pdf
│
├── README.md
│
└── requirements.txt
```



## 8. Limitations

- The analysis uses closing prices rather than adjusted closing prices. Corporate actions such as stock splits and dividends may affect calculated returns.
- Historical stock performance does not guarantee future results.
- Correlation does not imply causation.
- Financial time-series data may exhibit autocorrelation and volatility clustering.
- The analysis focuses on five selected stocks over a four-year period.

## 9. Conclusion

This project demonstrates the application of statistical analysis and time-series techniques to investigate historical stock market performance.

The findings highlight differences in stock returns and volatility, weak relationships between trading volume and daily returns, and stronger co-movement in volatility across the selected stocks.
