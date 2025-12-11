# 📈 Stock Market Prediction using LSTM  
*A Deep Learning–based Time Series Forecasting Project*

## 🔍 Overview  
This project builds an **LSTM-based deep learning model** to forecast short-term stock prices by learning temporal dependencies from historical market data. The model predicts **two-day-ahead closing prices** using a **50-day sliding window**.

Developed as a **Course Project (EE Dept.) under Prof. Rajesh M. Hegde**.

---

## 🎯 Objective  
- Develop a deep learning model for stock price forecasting.  
- Capture sequential patterns using LSTM networks.  

---

## 🛠️ Approach  

### **1️⃣ Data Preprocessing**
- Normalization & scaling  
- Missing value handling  
- Creating 50-day input windows  
- Chronological train–test split  

### **2️⃣ Model Architecture (TensorFlow/Keras)**
- 2-layer LSTM network  
- Dense regression output  
- Adam optimizer + MSE loss  
- EarlyStopping for regularization  

### **3️⃣ Training**
- Trained on **10 years of historical stock data**  
- Predicts **2-day-ahead closing prices**  

---

## 📊 Results  

| Metric | Value |
|--------|-------|
| **RMSE** | **6.5%** |
| **Directional Accuracy** | **95.3%** |

The model demonstrates strong short-term forecasting performance.

---

## 📂 Repository Structure  
