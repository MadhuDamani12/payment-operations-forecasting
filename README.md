# Payment Operations Intelligence

Forecasting daily bank-transfer demand for payment-processing capacity, operational monitoring, and resource planning.

## Business question

How accurately can near-term FPX transaction demand be forecast, and which model provides the most practical balance of accuracy, interpretability, and operational usefulness?

FPX is Malaysia's online bank-transfer payment gateway. The project analyzes combined business-to-consumer and business-to-business transaction volume from January 2020 through June 2026.

## Project highlights

- Analyzed 2,367 daily observations from a public financial-services dataset
- Restored two missing calendar dates with same-weekday estimates to preserve weekly seasonality
- Tested 12 candidate SARIMA specifications using AIC, BIC, and residual diagnostics
- Benchmarked SARIMA against XGBoost with lag, rolling, and calendar features
- Evaluated both models on a chronological ten-day holdout period
- Converted model outputs into payment-capacity, monitoring, and staffing decisions

## Results

| Model | Holdout RMSE | Relative result |
|---|---:|---|
| SARIMA | 554,473 transactions | Preferred model |
| XGBoost | 638,198 transactions | 13.1% higher RMSE |

The selected SARIMA model produced a 13.1% lower holdout RMSE than XGBoost. SARIMA also provided interpretable weekly seasonality and statistically grounded prediction intervals, making it more suitable for short-term operational planning in the tested setting.

## Business applications

- Set daily payment-processing capacity and safety buffers
- Anticipate high-volume periods and operational workload
- Flag actual transaction volumes outside forecast intervals
- Schedule reconciliation, monitoring, and support resources
- Compare fixed-capacity planning with forecast-driven planning

## Analytical approach

1. Created a complete daily series and resolved missing dates
2. Applied a log transformation to stabilize variance
3. Tested stationarity with Augmented Dickey-Fuller tests
4. Modeled weekly seasonality through seasonal differencing
5. Compared candidate SARIMA models with information criteria and residual diagnostics
6. Generated bias-adjusted forecasts with 80% and 95% prediction intervals
7. Built an XGBoost benchmark from lag, rolling, and calendar features
8. Compared models on an untouched chronological holdout period

## Repository structure

```text
analysis/
  payment_operations_forecasting.Rmd
data/
  trnsc_daily_fpx.xlsx
  README.md
report/
  payment_operations_forecasting_report.pdf
```

## Reproduce the analysis

The analysis uses R with the following packages:

```r
install.packages(c(
  "TSA", "ggplot2", "dplyr", "forecast", "tseries",
  "readxl", "tidyr", "lubridate", "scales", "xgboost"
))
```

Open `analysis/payment_operations_forecasting.Rmd` from the repository root and knit the document. The included workbook is a fixed project snapshot of the public dataset.

## Limitations

- Model comparison uses a ten-day holdout period
- Residual autocorrelation remains in the selected SARIMA specification
- Holiday, promotional, outage, and policy variables are not included
- Production evaluation should use rolling-origin validation across several historical windows

## Data source and attribution

Daily FPX transaction data is published by [data.gov.my](https://data.gov.my/data-catalogue/trnsc_daily_fpx), sourced from Payments Network Malaysia and the Central Bank of Malaysia. The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Author

Madhu Rajesh Damani
