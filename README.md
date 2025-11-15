# Time Series Analysis and Forecasting of Stock Prices (GOOGL)

This project focuses on analyzing and forecasting stock market data using time series techniques, with a main emphasis on ARIMA modeling. The dataset is obtained using the `yfinance` library, and the analysis includes exploratory data analysis (EDA), moving averages, decomposition, stationarity checks, model building, forecasting, and evaluation.

---

## Project Requirements and What Has Been Done

### 1. Data Loading and Preparation
- Downloaded daily stock data for Google (GOOGL) using `yfinance`.
- Converted the Date index into a proper datetime column and set it as the index.
- Checked data structure, data types, and summary statistics.

### 2. Exploratory Data Analysis (EDA)
- Plotted the closing price over time.
- Created histograms for all key numerical variables including Open, Close, High, Low, and Volume.
- Reviewed distributions and identified general patterns.

### 3. Moving Average and Trend Analysis
- Explained the concept of moving averages in time series.
- Calculated the 7-day moving average for the closing price.
- Visualized both the original Close price and the moving average to observe trends.

### 4. Time Series Decomposition
- Applied additive decomposition using `seasonal_decompose` from statsmodels.
- Extracted and visualized Trend, Seasonality, and Residual components.
- Interpreted each component to understand stock behavior.

### 5. Stationarity Check (ADF Test)
- Explained the importance of stationarity in time series forecasting.
- Applied the Augmented Dickey-Fuller test on the Volume series.
- Interpreted ADF statistic and p-value to determine whether the data is stationary.

### 6. ARIMA Modeling and Forecasting
- Fitted an ARIMA(1, 0, 0) model on the Close price data.
- Forecasted the next 30 days of stock prices.
- Visualized the predicted values along with actual closing prices.
- Evaluated model performance using MAE, MSE, and RMSE.
- Provided interpretation of forecast results and model accuracy.

---

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yfinance
- Statsmodels
- Scikit-learn

---

## Project Structure

