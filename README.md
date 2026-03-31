# 🏠 House Price Prediction

## 📌 Overview
This project focuses on predicting house prices using machine learning techniques based on various features such as area, number of bedrooms, location, and more.

The goal is to analyze the dataset, perform feature engineering, and build predictive models to estimate house prices accurately.

---

## 📊 Dataset
- Source: Public dataset from GitHub (rashida048 repository)
- Contains 21 features including:
  - Bedrooms, Bathrooms
  - Square footage (living, lot, basement)
  - Floors, Waterfront, View
  - Location (latitude, longitude, zipcode)
  - Year built & renovated

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Folium (for map visualization)

---

## 🔍 Data Preprocessing
- Removed unnecessary columns (id, date)
- Converted data types (bathrooms, floors)
- Created new features:
  - `age` from year built
  - `renovated` (binary)
- Applied feature scaling on numerical columns

---

## 📈 Exploratory Data Analysis (EDA)
- Correlation analysis to identify important features
- Heatmap visualization for feature relationships
- Scatter plots & bar plots for insights

📌 Key Insight:
- `sqft_living`, `grade`, and `bathrooms` have strong impact on price

---

## 🗺️ Geospatial Analysis
- Used latitude and longitude to visualize house locations
- Created map using Folium to understand price distribution by location

---

## 🤖 Model Building

### Models Used:
1. Linear Regression (with Pipeline)
2. Ridge Regression
3. Random Forest Regressor

### Pipeline:
- StandardScaler
- PolynomialFeatures
- Linear Regression

---

## 📊 Model Performance

| Model                  | R² Score |
|----------------------|---------|
| Linear Regression     | ~0.82   |
| Ridge Regression      | ~0.71   |
| Random Forest         | ~0.87 ✅ |

👉 As seen in the results (page 10–11), Random Forest performed the best :contentReference[oaicite:1]{index=1}

---

## 📉 Error Evaluation
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Visual comparison of prediction vs actual values was performed.

---

## 🔮 Prediction Example

```python
price = regressor.predict([[bedrooms, bathrooms, sqft_living, ...]])
