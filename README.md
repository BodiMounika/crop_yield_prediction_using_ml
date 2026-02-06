# Pesticide Usage Prediction using Machine Learning

This project builds a machine learning model to **predict future pesticide usage** (in tonnes of active ingredients) for different countries/regions based on historical data from 1990 to 2016.

The model uses **country name** (`Area`) and **year** as input features to forecast pesticide usage amounts.

## Project Overview

- **Goal**: Predict pesticide usage for any country in future years  
- **Dataset**: FAO pesticides usage data (`pesticides.csv`)  
- **Problem Type**: Regression  
- **Model**: Random Forest Regressor  
- **Main Libraries**: pandas, scikit-learn, matplotlib, seaborn  

## Dataset

- File: `pesticides.csv`  
- Source: Likely FAO (Food and Agriculture Organization) pesticides statistics  
- Columns used:
  - `Area` — Country or region name (categorical)  
  - `Year` — Year of measurement (1990–2016)  
  - `Value` — Pesticide usage in tonnes of active ingredients (target variable)  

## Features

- **Input features**:
  - Country (`Area`) - one-hot encoded
  - Year → standardized
- **Target**: Pesticide usage amount (`Value`)

## Model Pipeline

1. Data loading and filtering
2. Feature preprocessing:
   - One-hot encoding for countries
   - Standard scaling for year
3. Random Forest Regressor (100 trees)
4. Train/test split (80/20)
5. Model training & evaluation
6. Feature importance visualization
7. Prediction for future years

## Results (example output)

- R² Score: **~0.998 – 0.999** (very high because country is extremely predictive)
- MAE: usually a few hundred to few thousand tonnes (depending on scale)
- Most important features are usually:
  - Specific large countries (China, USA, Brazil, etc.)
  - Year (captures general trend)

## Installation

```bash
pip install pandas scikit-learn matplotlib seaborn# crop_yield_prediction_using_ml
