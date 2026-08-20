# 🌍 Smart AQI Monitoring & Early Warning System

An end-to-end machine learning project that predicts India's Air Quality Index (AQI) from real-time pollutant concentrations, and serves the model through an interactive Streamlit dashboard with health and policy advisories.

## Overview

- Trained and compared **Linear Regression**, **Random Forest**, and **XGBoost** on ~30K rows of historical city-level pollution data.
- Selected **XGBoost** as the production model based on error metrics.
- Deployed the model in a **Streamlit web app** that takes live pollutant inputs and returns a predicted AQI, risk category, health advisory, and policy recommendation.

## Model Performance

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 37.78 | 50.53 | 0.849 |
| Random Forest | 24.71 | 37.23 | 0.918 |
| **XGBoost (final)** | **24.47** | **36.63** | **0.921** |

## Features

- Predicts AQI from 7 pollutant readings: PM2.5, PM10, NO, NO2, NOx, CO, O3
- Categorizes air quality (Good → Severe) using the standard Indian AQI bucket scale
- Generates a health advisory and an environmental policy suggestion per prediction
- Visualizes pollutant concentration breakdown and model feature importance

## Tech Stack

Python · pandas · scikit-learn · XGBoost · Streamlit · Matplotlib · Seaborn

## Project Structure

```
├── AQI_project.ipynb        # Data cleaning, EDA, model training & comparison
├── aqi_deploy.py             # Streamlit app for live predictions
├── aqi_xgboost_model.pkl     # Trained XGBoost model
├── final_dataset.csv         # Training dataset (city-level pollution data)
└── README.md
```

## How to Run

```bash
git clone https://github.com/<your-username>/aqi-predictor.git
cd aqi-predictor
pip install streamlit numpy pandas matplotlib joblib xgboost scikit-learn
streamlit run aqi_deploy.py
```

## Dataset

City-level daily air quality readings including PM2.5, PM10, NO, NO2, NOx, CO, O3, and ground-truth AQI values.

## Future Improvements

- Add real-time API integration (e.g. CPCB/OpenAQ) instead of manual input
- Retrain with time-series features (lag values, seasonality)
- Add city-wise model comparison
