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

See [Update: actual result](#update-actual-result) for how this compared with the real closing price.

## Limitations and next steps

- **No out-of-sample evaluation yet.** The model was trained on all the data and forecasts one day ahead. A proper next step is a hold-out test (for example the last 30 days) and measuring error with RMSE or MAPE.
- **Residuals are not normally distributed** (Jarque-Bera p = 0.00) **and volatility changes over time** (heteroskedasticity H = 2.17). A GARCH model could capture these volatility swings better.
- **Small search space.** The grid only covered p and q from 0 to 1. A wider range, or `auto_arima`, might find a better fit.
- **Adjusted vs. actual price.** Older prices in the dataset are adjusted for dividends, so they look lower than what trading apps showed at the time. The latest prices are not affected.
- Stock prices are influenced by news and market sentiment that a purely historical model can't see, so this forecast isn't investment advice.

## Update: actual result

BBCA closed at **Rp5,950** on 12 October 2026.

| | Price |
|---|---|
| Last close in the training data (9 October 2026) | Rp6,050 |
| Forecast for 12 October 2026 | Rp6,053.91 |
| Actual close on 12 October 2026 | Rp5,950 |
| **Error** | **Rp103.91 (1.75%)** |

Adjusted prices only change for dates before a dividend or split, so the most recent adjusted close matches the price on the exchange. That makes this comparison fair.

**Why the forecast missed**

- **The model mostly carried the last price forward.** The forecast was only about Rp4 above the previous close. On a price series that moves close to a random walk, ARIMA(1,1,1) can estimate the price level but can't tell whether tomorrow will be up or down. BBCA dropped about 1.65% that day, and the model had no way to see that coming.
- **The miss is within the model's own expected range.** The fitted model puts normal day-to-day noise at about ±Rp117 (sigma² = 13,630). A Rp104 error is a normal trading day, not a broken model.
- **The market was under pressure, and price history doesn't show why.** Reports tied BBCA's decline around this date to a weaker IHSG. In the weeks before, analysts also pointed to foreign investors net selling about Rp32.1 trillion of Indonesian stocks year to date, a higher country risk premium, and uncertainty ahead of the November MSCI review. None of these are inputs to a model that only sees past prices. I couldn't find company-specific news for 12 October itself.

**What I'd change next time**

- Add outside factors as inputs (IHSG, foreign net flows, the rupiah exchange rate), for example with ARIMAX.
- Judge the model on many days with a rolling backtest instead of a single forecast.
- Remember that sudden shocks are out of reach for this kind of model. A week later, on 19 October 2026, BBCA opened 6.86% lower at Rp4,820 as the IHSG fell more than 5%.

Sources: [Fortune IDN, 12 Oct](https://www.fortuneidn.com/market/harga-saham-pt-bank-central-asia-tbk-bbca-hari-ini-12-october-2026-00-k4c38-9wyc1w) · [Fortune IDN, 13 Oct](https://www.fortuneidn.com/market/harga-saham-pt-bank-central-asia-tbk-bbca-hari-ini-13-october-2026-00-k4c38-5wl401) · [Kontan, 4 Oct](https://keuangan.kontan.co.id/news/menakar-taji-saham-bca-bbca-hingga-akhir-tahun-2026) · [Bisnis.com, 19 Oct](https://finansial.bisnis.com/read/20261019/90/2013690/bca-bbca-umumkan-buyback-saham-lanjutan)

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
