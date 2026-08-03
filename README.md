# Revenue & Stock Trend Forecaster

A lightweight time-series forecasting mini-project evaluating classical statistical and additive models on historical stock price data for HDFC Bank (`HDFCBANK.NS`). This project complements the portfolio by explicitly focusing on univariate time-series modeling, non-linear trend decomposition, and uncertainty quantification—techniques distinct from machine learning classification or deep learning.

## Core Objective
Forecast financial time-series trends using classical statistical approaches and provide clear uncertainty visualization via confidence interval bands to support financial scenario analysis.

## Methodology
1. **Data Acquisition:** Retreived historical daily closing prices for HDFC Bank via `yfinance`.
2. **Prophet Model (Meta):** Fitted an additive time-series model decomposing trend, weekly, and yearly seasonal components alongside a 95% uncertainty interval band.
3. **ARIMA Model Baseline:** Fitted a classical `ARIMA(1,1,1)` statistical baseline using `statsmodels` to compare short-term lag dependencies against Prophet's trend decomposition.
4. **Validation Strategy:** Evaluated models chronologically using an 80/20 train/test split.

## Performance Evaluation
- **ARIMA (1,1,1):** MAE: ~87.90 INR | RMSE: ~102.99 INR
- **Prophet:** MAE: ~106.92 INR | RMSE: ~123.50 INR

## Key Takeaway
While ARIMA provides a strong short-term baseline, Prophet excels at long-term macro trend extraction and uncertainty bounds mapping, making it useful for financial planning and risk stress-testing.

## Technical Disclaimer
**This repository is strictly a technical demonstration of time-series forecasting methodology, not investment advice.** Stock market dynamics are influenced by macroeconomic shifts, monetary policies, corporate earnings releases, and unpredictable news events that univariate historical models cannot capture.