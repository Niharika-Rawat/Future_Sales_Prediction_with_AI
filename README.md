# Future_Sales_Prediction_with_AI

**Project Overview** : This is a time series model to forecast the number of airline passengers for future months. This project provides a comprehensive, step-by-step guide to time series analysis, from data decomposition and stationarity testing to building and evaluating ARIMA and SARIMA models.

**Libraries Used** : 
 - pandas
 - Numpy
 - Matplotlib
 - seaborn
 - statsmodels

**Key Steps Undertaken** :

- Decomposed the time series to identify its underlying trend and strong yearly seasonality.
- Confirmed non-stationarity using the Augmented Dickey-Fuller test.
- Transformed the data using log transforms and differencing to achieve stationarity, a prerequisite for ARIMA modeling.
- Used ACF/PACF plots to identify the initial parameters for our model.
- Built a baseline ARIMA model which captured the trend but failed to model the seasonality.
- Built an advanced SARIMA model that successfully captured both trend and seasonality, resulting in a much more accurate forecast.
- Evaluated the final model on the original scale using RMSE.
