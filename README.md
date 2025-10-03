
# **Time Series Forecasting of ICICI Bank Stock Price using ARIMA, LSTM & RNN**

This project provides a detailed analysis and implementation of various time-series models to forecast the **Volume Weighted Average Price (VWAP)** of ICICI Bank's stock. It compares a classical statistical model (ARIMA) with deep learning models (LSTM and RNN) to determine the most effective forecasting method.

## **1. Project Objective**

The primary goal is to build, train, and evaluate robust forecasting models for stock price prediction. By comparing ARIMA, LSTM, and RNN, the project aims to highlight the strengths and weaknesses of different approaches for handling sequential financial data.

## **2. Dataset**

* **Source**: Nifty-50 Stock Market Data.
* **Ticker**: ICICI Bank.
* **Time Period**: January 1, 2000, to December 31, 2019.
* **Target Variable**: `VWAP` (Volume Weighted Average Price).
* **Features Used**: `Open`, `High`, `Low`, `Close`, `Volume`, `VWAP`.

## **3. Data Preprocessing & Exploratory Data Analysis (EDA)**

1.  **Data Loading**: The dataset for ICICI Bank is loaded from the source CSV file.
2.  **Handling Missing Values**:
    * Rows with missing `Deliverable Volume` are identified and removed to ensure data integrity.
    * Missing values in the `Trades` column are imputed using the mean of the column.
3.  **Data Stationarity Check**:
    * The **Augmented Dickey-Fuller (ADF) test** is performed on the `VWAP` time series to check for stationarity. The test helps determine if the statistical properties of the series (like mean and variance) are constant over time.
4.  **Visualization**:
    * The `VWAP` is plotted against time to visually inspect for trends, seasonality, and other patterns.
    * **Autocorrelation Function (ACF)** and **Partial Autocorrelation Function (PACF)** plots are generated to help determine the parameters for the ARIMA model.

## **4. Model Implementation & Training**

The data is split into a training set (80%) and a testing set (20%) for model evaluation.

### **4.1. ARIMA Model**

1.  **Parameter Selection**: Based on the ACF and PACF plots, the parameters for the ARIMA model are chosen.
    * **p (Auto-Regressive order)**: 1
    * **d (Integrated order/differencing)**: 1
    * **q (Moving-Average order)**: 1
2.  **Model Fitting**: An ARIMA(1,1,1) model is fitted on the training data.
3.  **Prediction**: The trained model is used to make predictions on the test set.

### **4.2. Deep Learning Models (LSTM & RNN)**

1.  **Data Scaling**: The `VWAP` data is scaled to a range between 0 and 1 using the **MinMaxScaler**. This normalization step is crucial for the stable training of neural networks.
2.  **Creating Sequential Data**: The time-series data is transformed into sequences. For each sequence, the model uses the previous 60 days of `VWAP` data to predict the value for the next day.
3.  **Model Architecture**:
    * **LSTM Model**: A sequential model is built with an LSTM layer followed by a Dense output layer.
    * **RNN Model**: A sequential model is built with a Simple RNN layer followed by a Dense output layer.
4.  **Training**: Both the LSTM and RNN models are compiled using the **Adam optimizer** and **mean squared error** as the loss function. They are trained for 50 epochs.
5.  **Prediction**: After training, the models predict the `VWAP` on the test data. The predicted values are then inverse-transformed back to their original scale for evaluation.

## **5. Performance Evaluation & Results**

### **5.1. Evaluation Metrics**

The models are evaluated based on two key metrics:
* **Root Mean Squared Error (RMSE)**: Measures the standard deviation of the prediction errors.
* **Mean Absolute Error (MAE)**: Measures the average magnitude of the errors.

### **5.2. Quantitative Results**

The final performance of each model on the test data is summarized below:

| Model | RMSE | MAE |
| :--- | :--- | :--- |
| ARIMA | 10.08 | Not Calculated |
| **LSTM** | **5.83** | **4.23** |
| RNN | 5.84 | 4.42 |

### **5.3. Visual Comparison**

The actual `VWAP` values from the test set are plotted against the predicted values from each model. The visualizations clearly show that the LSTM and RNN models track the actual stock price much more closely than the ARIMA model.

## **6. Conclusion**

The results demonstrate that deep learning models significantly outperform the classical ARIMA model in this forecasting task. While the RNN provides a good prediction, the **LSTM model delivers the best performance** with the lowest RMSE and MAE. This is attributed to LSTM's ability to effectively capture long-term dependencies and complex patterns in the financial time-series data, making it the most suitable model for this application.