# Car-Price-Prediction
# 🚗 Car Price Prediction

[![Python](https://img.shields.io/badge/Python-3.9-blue)](https://www.python.org/)
[![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab)](https://colab.research.google.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?logo=xgboost)](https://xgboost.ai/)
[![Accuracy](https://img.shields.io/badge/R²%20Score-91%25-brightgreen)](#)

---

## 📌 Overview

Buying or selling a used car can be challenging due to the lack of transparent pricing. This project uses **machine learning** to predict the resale price of used cars based on various features like brand, model, year, mileage, fuel type, and more.

**The goal:** Provide accurate price estimates to help buyers and sellers make informed decisions in the used car market.

---

## 🎯 Key Features

- ✅ **Data Cleaning** – Handles missing values, removes outliers, and corrects data types
- 📊 **Exploratory Data Analysis (EDA)** – Visualizes price distributions, brand popularity, and feature correlations
- 🔍 **Feature Engineering** – Creates new features like car age, brand popularity, and price per kilometer
- 🤖 **Multiple Models Tested** – Linear Regression, Decision Tree, Random Forest, XGBoost
- 📈 **Model Evaluation** – R² Score, RMSE, MAE, and Cross-Validation
- 💰 **Feature Importance Analysis** – Identifies key factors affecting car prices

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.9 |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Machine Learning | Scikit-learn, XGBoost |
| Hyperparameter Tuning | GridSearchCV, RandomizedSearchCV |
| Development Environment | Google Colab / Jupyter Notebook |

---

## 📊 Dataset

The dataset contains **~5,000 car listings** with the following features:

| Feature | Description |
|---------|-------------|
| `name` | Car brand and model name |
| `year` | Manufacturing year |
| `selling_price` | **Target variable** – Resale price in INR |
| `km_driven` | Total kilometers driven |
| `fuel` | Fuel type (Petrol/Diesel/CNG/LPG) |
| `seller_type` | Individual or Dealer |
| `transmission` | Manual or Automatic |
| `owner` | Number of previous owners |
| `mileage` | Mileage in kmpl |
| `engine` | Engine capacity in CC |
| `max_power` | Maximum power in bhp |
| `torque` | Torque in Nm |
| `seats` | Number of seats |

> **Source:** [Car Price Prediction Dataset – Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

---

## 🧠 Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution of car prices (right-skewed → log transformation applied)
- Price trends by brand, fuel type, and transmission
- Correlation heatmap to identify feature relationships
- Outlier detection using IQR method

### 2. Feature Engineering
- Created `car_age` = Current year - Manufacturing year
- Extracted `brand` from car name
- Created `price_per_km` = Price / Kilometers driven
- Encoded categorical variables using One-Hot Encoding
- Scaled numerical features using StandardScaler

### 3. Model Training
Applied multiple algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor
- Gradient Boosting Regressor

### 4. Hyperparameter Tuning
- Used **GridSearchCV** for optimal parameter selection
- Applied 5-fold cross-validation

### 5. Evaluation Metrics
- R² Score (Coefficient of Determination)
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- MAPE (Mean Absolute Percentage Error)

---

## 📈 Results

| Model | R² Score | RMSE (INR) | MAE (INR) | MAPE |
|-------|----------|------------|-----------|------|
| Linear Regression | 0.72 | 1,85,000 | 1,42,000 | 18.5% |
| Decision Tree | 0.84 | 1,20,000 | 85,000 | 11.2% |
| Random Forest | 0.89 | 95,000 | 68,000 | 8.7% |
| **XGBoost** | **0.91** | **82,000** | **58,000** | **7.4%** |
| Gradient Boosting | 0.90 | 87,000 | 62,000 | 8.1% |

### 🔑 Top Predictors of Car Price

1. 🏗️ **Car Brand** – Luxury brands command higher prices
2. 📅 **Car Age** – Newer cars = higher price
3. 🔢 **Kilometers Driven** – Lower mileage = higher price
4. ⚡ **Max Power** – More powerful cars are more expensive
5. 🔧 **Transmission** – Automatic cars cost more than manual
6. ⛽ **Fuel Type** – Diesel > Petrol > CNG (in resale)

---

## 💼 Business Impact

- 🎯 Provides **accurate price estimates** for used cars
- 🛒 Helps **buyers** avoid overpaying
- 💰 Helps **sellers** price competitively
- 🏢 Used car dealerships can **optimize inventory pricing**
- 📊 Enables **market trend analysis** for different car segments

---

## 🚀 How to Run This Project

### Prerequisites
- Python 3.9+
- Google Colab or Jupyter Notebook
- Git (for cloning)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/car-price-prediction.git
   cd car-price-prediction
