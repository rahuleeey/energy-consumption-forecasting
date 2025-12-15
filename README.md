# Energy Consumption Forecasting – Summary

## 1. Problem Statement
The objective of this project is to forecast electrical energy consumption using
historical demand data from **2003 to 2014**. Accurate energy forecasting is essential
for efficient power generation planning and effective load management.

## 2. Dataset Description
The dataset contains **time-series electric demand data** indexed by date.
The data is:
- Clean
- Sequential
- Suitable for time-series regression and forecasting techniques

## 3. Data Preprocessing
The following preprocessing steps were performed:
- Converted the date column to `datetime` format and set it as the index
- Sorted data chronologically to preserve temporal dependencies
- Split the dataset into:
  - Training set
  - Validation set
  - Test set (future unseen data)
- Applied **MinMax scaling** using only the training data to avoid data leakage
- Used **time-series windowing** to transform the data into a supervised learning
  format for deep learning models

## 4. Models Implemented

### 4.1 ARIMA Model
- Classical statistical time-series model
- Implemented as a univariate baseline model using only demand values
- Used **ARIMA(1,1,1)** configuration
- No scaling or windowing required

### 4.2 LSTM Model
- Long Short-Term Memory (LSTM) is a recurrent neural network designed to capture
  long-term dependencies in time-series data
- Two-layer LSTM architecture
- Applied **early stopping** to prevent overfitting
- Trained on sequential windows of historical demand data

### 4.3 GRU Model
- Gated Recurrent Unit (GRU) is a simplified variant of LSTM with fewer parameters
- Implemented using the same preprocessing and windowing strategy as LSTM
- Achieves comparable accuracy with lower computational complexity

## 5. Evaluation Metrics
Model performance was evaluated using:
- **Root Mean Squared Error (RMSE)**
- **Mean Absolute Error (MAE)**

These metrics measure prediction accuracy on unseen test data.

## 6. Results and Comparison
- ARIMA served as a baseline model
- LSTM and GRU captured temporal patterns more effectively than ARIMA
- Deep learning models demonstrated improved forecasting accuracy
- GRU performed similarly to LSTM while being more computationally efficient

## 7. Conclusion
This project demonstrates that deep learning models such as **LSTM** and **GRU**
are well-suited for energy consumption forecasting. While **ARIMA** provides a
simple and interpretable baseline, recurrent neural networks offer superior
performance by learning complex temporal dependencies.  
GRU provides an effective trade-off between accuracy and computational efficiency.
