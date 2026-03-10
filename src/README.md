# Battery State of Charge (SoC) Prediction and Analysis

This repository contains the code, data processing pipeline, and results for a project on **State of Charge (SoC) prediction** for Electric Vehicle (EV) batteries.  
The project integrates **regression**, **classification**, and **time-series modeling** to evaluate SoC using real-world telemetry data.

---

## Project Overview
- **Objective:** Predict and monitor the State of Charge (SoC) for EV batteries to improve battery health, predictive maintenance, and energy management.
- **Data:** 330+ days of real-world telemetry with 60+ features, including:
  - Location & Movement (speed, elevation, distance)
  - Tire Info (temperature, pressure)
  - External Factors (ambient temperature)
  - Battery Characteristics (voltage, current, internal temperature)
- **Target Variable:**  
  `SoC` – State of Charge (continuous for regression, binned into classes for classification)

---

## Features
- **Extensive EDA:** Correlation analysis, time-based SoC trends, feature engineering.
- **Feature Selection:** Mutual Information and correlation-based selection for regression and classification.
- **Time-Series Modeling:** AR, ARX, and ARIMAX models for temporal SoC prediction.
- **Regression Models:** Random Forest, XGBoost, Linear Regression, Decision Tree, Neural Network.
- **Classification Models:** XGBoost, LightGBM, Random Forest, Decision Tree, Logistic Regression.
- **Hybrid Framework:** Regression output combined with class-based thresholds for SoC category alerts.

---

## Key Results
- **Regression:** Random Forest (tuned) achieved MAE 0.17 and MSE 1.06 on validation.
- **Classification:** XGBoost achieved 96.1% accuracy, Macro F1-score 0.76.
- **Hybrid:** Combines regression precision with classification interpretability for real-time monitoring.

---

## Requirements
- Python 3.9+
- pip 3

---

##  Installation (Local)

1. **Clone the repository**
```bash
git clone https://gitlab.computing.dcu.ie/shubhammanish.hedavkar2/2025-mcm-evbatteryls.git
 
2. **Install Dependencies**
```bash
pip install -r requirements.txt
