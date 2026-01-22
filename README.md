# 📈 Stock Price Predictor - ML Models Comparison

A machine learning project comparing different models (Linear Regression, RNN, LSTM, GRU) for time-series forecasting of stock prices using historical OHLC data.

## 📊 Project Overview

This project implements and compares multiple machine learning models for stock price prediction:
- **Linear Regression** (Baseline)
- **Recurrent Neural Network (RNN)**
- **Long Short-Term Memory (LSTM)**
- **Gated Recurrent Unit (GRU)**

The models are trained on historical stock data from TATA NSE Global Beverages Limited to predict closing prices based on Open, High, Low, and Close values.

## 🎯 Results Summary

| Model | MAE (%) | RMSE (%) | Performance |
|-------|---------|----------|-------------|
| Linear Regression | 5.25 | 6.99 | ✅ Good |
| RNN | 8.21 | 9.97 | ⚠️ Acceptable |
| LSTM | 10.44 | 12.37 | ⚠️ Acceptable |
| **GRU** | **5.22** | **6.98** | ✅ **Best** |

*Note: MAE/RMSE values are percentages of a $100 stock price*

## 🛠️ Tech Stack

- **Python 3.8+**
- **TensorFlow/Keras** - Deep learning models
- **Scikit-learn** - Linear Regression & metrics
- **Pandas & NumPy** - Data manipulation
- **Matplotlib & Seaborn** - Visualization
- **Jupyter Notebooks** - Exploration & analysis

## 📁 Dataset

**Source**: TATA NSE Global Beverages Limited  
**Features**: Date, Open, High, Low, Close  
**Time Period**: Historical daily data  
**Preprocessing**: Min-Max scaling (0-1), 60-day sliding window

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/Samar-Riaz/stock-price-predictor.git
cd stock-price-predictor
