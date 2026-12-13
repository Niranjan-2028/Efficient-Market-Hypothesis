# Weak Form Efficient Market Hypothesis
This study examines the weak form of the Efficient Market Hypothesis (EMH) by testing whether past price information can be used to predict future returns in Indian market’s indices and stocks over the period 2015 to 2025.
Under the weak form, security prices fully reflect all historical price data, so returns should follow a random walk and exhibit no serial dependence.
To evaluate the weak form market efficiency, this study performs a statistical analysis, including autocorrelation tests, z-value calculations, p-values, and variance ratio tests.
## Methodology
### 1. Data Collection
Historical adjusted closing prices of selected Indian indices (BSE Sensex, Nifty 50, Nifty Bank, Nifty IT) and Indian top stocks (Reliance Industries, HDFC Bank, Bharti Airtel, ICICI Bank, SBI, TCS, Kotak Mahindra Bank) collected from the Yahoo Finance for 2015 to 2025 because adjusted close prices account for corporate actions such as stock splits, bonus issues, and dividends.
The following pyhton code use to import the adjusted close price of the above indices and stocks:
``` python
import yfinance as yf

tickers = {
    "^NSEI",
    "^BSESN",
    "^NSEBANK",
    "^CNXIT",
    "RELIANCE.NS",
    "HDFCBANK.NS",
    "BHARTIARTL.NS",
    "ICICIBANK.NS",
    "SBIN.NS",
    "TCS.NS",
    "KOTAKBANK.NS",
}

adjusted_close_prices = yf.download(
    tickers,
    start = "2015-01-01",
    end = "2025-12-31",
    progress=False,
     auto_adjust=True
)["Close"]
adjusted_close_prices = adjusted_close_prices.dropna()

adjusted_close_prices = adjusted_close_prices.rename(columns ={
    "^NSEI" : "NIFTY_50",
    "^BSESN" : "SENSEX",
    "^NSEBANK" : "NIFTY_BANK",
    "^CNXIT" : "NIFTY_IT",
    "RELIANCE.NS" : "Reliance Industries",
    "HDFCBANK.NS" : "HDFC Bank",
    "BHARTIARTL.NS" : "Bharti Airtel",
    "ICICIBANK.NS" : "ICICI Bank",
    "SBIN.NS" : "State Bank of India",
    "TCS.NS" : "TCS",
    "KOTAKBANK.NS" : "Kotak Mahindra Bank",
} )
```

### 2. Return Calculation
Daily adjusted close prices are transformed into the logarithmic returns. The following formula is used to transform the daily adjusted closing prices into logarithmic returns:
<img width="1063" height="161" alt="image" src="https://github.com/user-attachments/assets/24a61f31-1065-4722-bb1d-b5946bbcac00" />
The following code used for the calculation of logarithmic daily, weekly, monthly, and yearly returns:
```python
import pandas as pd
import numpy as np

#  Daily Returns
daily_logarithmic_returns = np.log(adjusted_close_prices/adjusted_close_prices.shift(1)).dropna()

#Weekly returns
weekly_close_prices = adjusted_close_prices.resample("W-FRI").last()
weekly_logarithmic_returns = np.log(weekly_close_prices/weekly_close_prices.shift(1)).dropna()

# Monthly returns
monthly_close_prices = adjusted_close_prices.resample("ME").last()
monthly_logarithmic_returns = np.log(monthly_close_prices/monthly_close_prices.shift(1)).dropna()

# yearly returns
yearly_close_prices = adjusted_close_prices.resample("YE").last()
yearly_logarithmic_returns = np.log(yearly_close_prices/yearly_close_prices.shift(1)).dropna()
```
### 3. Correlation Calculation
Correlation measures the linear relationship between the returns (weekly, monthly, yearly returns) and their own lagged values (1, 2, 5, 21, 250-days lag).
Under the Weak-Form Efficient Market Hypothesis, the returns correlation across the different lagged and weekly, monthly, and yearly returns should be close to 0. This indicate that past price cannot be used to predict the future price movement.
The below formula used to calculate the correlation: 
<img width="1063" height="304" alt="image" src="https://github.com/user-attachments/assets/4cb66633-a90f-48a9-bc19-c1f2a68cb289" />

Use the following python code to evaluate the correlation between different lag and also on weekly, monthly, and yearly returns:

```python
# Correlation
correlations = {}

# At Different lag
for k in (1, 2, 5, 21, 250):
    correlation= daily_logarithmic_returns.corrwith(daily_logarithmic_returns.shift(k))
    correlations[f"{k}-days lags"] = correlation

# Correlation on weekly returns
weekly_correlation = weekly_logarithmic_returns.corrwith(weekly_logarithmic_returns.shift(1))
correlations["Weekly returns"] = weekly_correlation

# Correlation on monthly returns
monthly_correlation = monthly_logarithmic_returns.corrwith(monthly_logarithmic_returns.shift(1))
correlations["Monthly returns"] = monthly_correlation

# Correlation on yearly returns
yearly_correlation = yearly_logarithmic_returns.corrwith(yearly_logarithmic_returns.shift(1))
correlations["Yearly returns"] = yearly_correlation
```

### 4.	Non-Parametric Runs Test (Z-Statistic)
Standard linear correlation does not capture non-linear dependence or directional persistence. The z-value tests whether sequences of consecutive positive (+) and negative (-) return signs occur randomly around the mean or threshold, helping assess whether returns show momentum or reversal patterns.
The following formula used to find the z-value:
- **Expected Number of Runs:** The expected number of runs is the average number of groups of consecutive positive or negative returns that we expect if the returns are random. It is calculated by using the below formula:
<img width="1063" height="175" alt="image" src="https://github.com/user-attachments/assets/45c42694-353c-42ed-9a16-c30c374cb4bb" /> 


- **Variance of Runs:** It measures how much the expected number of runs can vary due to randomness. *Low variance* means the number of runs stays closer to its expected value. *High variance* means the number of runs can fluctuate more.
Use the below formula for the variance:
<img width="1013" height="126" alt="image" src="https://github.com/user-attachments/assets/03ea26a0-69bf-4dfa-827c-a3bb3159e339" />  

- **Standard Normal Z-Statistic:** The Z-statistic measures how far the actual number of runs is from the expected number of runs, in terms of standard deviations. It helps us determine whether the observed sequence of stock returns is consistent with randomness.
The below formula use to find the z-value:
<img width="1063" height="232" alt="image" src="https://github.com/user-attachments/assets/86552c05-2db6-4dbd-8c89-41585e02be80" />

#### Interpretation using Hypothesis Testing
H₀: Stock returns are randomly distributed with respect to their signs.

H₁: Stock returns are not randomly distributed with respect to their signs.

At a 5% significance level: 

|Z| > 1.96 => Reject H₀ that means Stock returns are not randomly distributed with respect to their signs.

|Z| <= 1.96 => Fail to reject H₀ that means Stock returns are randomly distributed with respect to their signs.















