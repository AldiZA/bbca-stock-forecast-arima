# BBCA Stock Price Forecast with ARIMA

One-day-ahead forecast of Bank Central Asia (BBCA.JK) closing price for Monday, 12 October 2026, using an ARIMA model.

This was a challenge project in Phase 1 of the Hacktiv8 Comprehensive Data Analytics (CODA) program.

## Data

- **Source:** Yahoo Finance, pulled with the `yfinance` library (ticker `BBCA.JK`)
- **Period:** 5 years of daily data, October 2021 to October 2026 (1,199 trading days)
- **Feature used:** adjusted closing price (`auto_adjust=True`, so dividends and stock splits are already accounted for)

## Approach

**1. Stationarity check (finding d)**

ARIMA needs a stationary series, so I ran the Augmented Dickey-Fuller test.

| Series | ADF statistic | p-value | Result |
|---|---|---|---|
| Original close price | -1.55 | 0.508 | Not stationary |
| After 1x differencing | -27.60 | 0.000 | Stationary |

One round of differencing was enough, so **d = 1**.

**2. ACF and PACF (estimating p and q)**

![ACF and PACF plot](images/acf_pacf.png)

Both plots show no strong lags after lag 0, and most values sit inside the significance band. That points to small p and q values (0 or 1), but the plots alone weren't conclusive.

**3. Grid search with AIC**

To pick the exact combination, I fit every candidate and compared AIC (lower is better).

| Model | AIC |
|---|---|
| ARIMA(0,1,0) | 14,829.22 |
| ARIMA(0,1,1) | 14,817.92 |
| ARIMA(1,1,0) | 14,819.77 |
| **ARIMA(1,1,1)** | **14,811.37** |

**4. Final model**

ARIMA(1,1,1) was trained on the full dataset.

- Both AR and MA coefficients are significant (p < 0.001)
- Ljung-Box test p-value = 0.77, so the residuals show no leftover autocorrelation

## Result

**Forecasted closing price of BBCA for 12 October 2026: Rp6,053.91** (adjusted price)

## Limitations and next steps

- **No out-of-sample evaluation yet.** The model was trained on all the data and forecasts one day ahead. A proper next step is a hold-out test (for example the last 30 days) and measuring error with RMSE or MAPE.
- **Residuals are not normally distributed** (Jarque-Bera p = 0.00) **and volatility changes over time** (heteroskedasticity H = 2.17). A GARCH model could capture these volatility swings better.
- **Small search space.** The grid only covered p and q from 0 to 1. A wider range, or `auto_arima`, might find a better fit.
- **Adjusted vs. actual price.** The forecast is on the adjusted price, which can differ from the price shown on trading apps.
- Stock prices are influenced by news and market sentiment that a purely historical model can't see, so this forecast isn't investment advice.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook bbca_arima_forecast.ipynb
```

Note: `yfinance` always pulls the latest 5 years of data, so rerunning the notebook today will give different numbers from the ones above.

## Tools

Python, pandas, yfinance, statsmodels, matplotlib

## Author

**Aldi Zulkarnaen Alamsyah**
[LinkedIn](https://www.linkedin.com/in/aldi-zulkarnaen/) · [GitHub](https://github.com/AldiZA)
