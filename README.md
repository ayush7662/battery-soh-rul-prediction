# 🔋 Battery State of Health (SOH) & Remaining Useful Life (RUL) Prediction

## 📌 Overview

This project focuses on predicting the **State of Health (SOH)** and **Remaining Useful Life (RUL)** of lithium-ion batteries using Machine Learning techniques.
The goal is to analyze battery degradation patterns and build predictive models for performance monitoring and failure prevention.

---

## 🚀 Objectives

* Predict **battery health (SOH)** using operational data
* Estimate **remaining useful life (RUL)** in terms of cycles
* Perform **data preprocessing and feature engineering**
* Train and evaluate machine learning models
* Visualize model performance

---

## 📊 Dataset

The dataset contains battery operational parameters such as:

* Voltage_measured
* Current_measured
* Temperature_measured
* State of Charge (SoC)
* Cycle number
* Battery ID
* State of Health (SoH)

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib

---

## ⚙️ Methodology

### 1. Data Preprocessing

* Removed missing values
* Structured dataset for modeling

### 2. Feature Engineering

* Created **Remaining Useful Life (RUL)**:
  RUL = Max Cycle - Current Cycle

### 3. Model Building

* Used **Random Forest Regressor** for:

  * SOH prediction
  * RUL prediction

### 4. Evaluation

* Used **Mean Absolute Error (MAE)** as evaluation metric

---

## 📈 Results

* **SOH MAE:** 0.75
* **RUL MAE:** 1.57

👉 The model shows strong performance with low prediction error, making it suitable for battery health monitoring applications.

---

## 📊 Visualizations

* Actual vs Predicted SOH
* Actual vs Predicted RUL
* Feature Importance Analysis

---

## 📁 Project Structure

battery-soh-rul-prediction/
│
├── data/
│   └── battery_health_dataset.csv
│
├── src/
│   └── model.py
│
├── outputs/
│   ├── plots/
│   └── results.csv
│
├── README.md
└── requirements.txt

---

## ▶️ How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/battery-soh-rul-prediction.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the model:

```
python src/model.py
```

---

## 💡 Future Improvements

* Implement **XGBoost / LSTM models**
* Build **real-time dashboard (Streamlit)**
* Add **anomaly detection for battery failure**
* Hyperparameter tuning for improved accuracy

---

## 🧠 Key Learnings

* Time-series data handling
* Feature engineering for degradation modeling
* Machine learning for predictive maintenance
* Model evaluation and visualization

---

## 📌 Conclusion

This project demonstrates how machine learning can be applied to predict battery degradation and estimate remaining life, which is crucial for energy systems, electric vehicles, and industrial applications.

---

## 👨‍💻 Author

Ayush Raj
