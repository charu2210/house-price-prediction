# House Price Prediction using Machine Learning

## Project Overview

This project aims to predict residential house prices using various property features such as area, number of bedrooms, bathrooms, stories, parking availability, furnishing status, and additional amenities.

The project demonstrates a complete machine learning workflow including:

* Data Loading and Exploration
* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Regression Model Development
* Model Evaluation
* Feature Importance Analysis
* Business Insights and Recommendations

This project was completed as part of the **Week 1 Internship Assignment**.

---

## Dataset

**Source:** Kaggle Housing Prices Dataset

The dataset contains information about residential properties including:

* Area
* Bedrooms
* Bathrooms
* Stories
* Parking Spaces
* Main Road Access
* Guest Room Availability
* Basement Availability
* Hot Water Heating
* Air Conditioning
* Preferred Area Status
* Furnishing Status
* House Price (Target Variable)

---

## Technologies Used

| Tool             | Purpose                 |
| ---------------- | ----------------------- |
| Python           | Programming Language    |
| Pandas           | Data Processing         |
| NumPy            | Numerical Computation   |
| Scikit-Learn     | Machine Learning        |
| Matplotlib       | Visualization           |
| Seaborn          | Visualization           |
| Jupyter Notebook | Development Environment |

---

## Data Preprocessing

The following preprocessing steps were performed:

* Duplicate record removal
* Missing value handling
* Categorical variable encoding using One-Hot Encoding
* Feature selection
* Train-Test Split (80:20)

---

## Machine Learning Models

### 1. Linear Regression

A baseline regression model used to predict house prices.

### 2. Random Forest Regressor

An ensemble learning model used for comparison with Linear Regression.

---

## Model Performance

| Model                   | MAE       | RMSE      | R² Score |
| ----------------------- | --------- | --------- | -------- |
| Linear Regression       | 970,043   | 1,324,507 | 0.653    |
| Random Forest Regressor | 1,013,969 | 1,398,116 | 0.613    |

### Best Performing Model

**Linear Regression**

The Linear Regression model achieved the lowest prediction error and the highest R² score, explaining approximately 65.3% of the variation in house prices.

---

## Feature Importance Analysis

Top features influencing house prices:

1. Area (46.85%)
2. Bathrooms (15.26%)
3. Air Conditioning Availability (6.02%)
4. Parking Capacity (5.73%)
5. Number of Stories (5.71%)

Property area was found to be the most influential factor affecting house prices.

---

## Visualizations

The project includes the following visualizations:

### House Price Distribution

Displays the distribution of house prices across the dataset.

### Correlation Heatmap

Shows relationships between different features and house prices.

### Actual vs Predicted Prices

Compares model predictions against actual house prices.

### Feature Importance Chart

Highlights the most influential features affecting house prices.

---

## Key Insights

* Larger properties generally have higher market value.
* Properties with more bathrooms tend to be priced higher.
* Air conditioning and parking facilities positively influence house prices.
* Multi-story houses command higher prices.
* Furnishing status also contributes to property valuation.

---

## Business Recommendation

Real estate companies should focus on property area, bathroom count, parking availability, and premium amenities when determining listing prices. These factors have the strongest influence on property value and can improve pricing accuracy.

---

## Project Structure

```text
HousePricePrediction/

├── analysis.ipynb
├── Housing.csv
├── summary.pdf
│
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    ├── actual_vs_predicted.png
    └── feature_importance.png
```

---

## Author

**Charu Malik**

Manipal University Jaipur

B.Tech CSE (Data Science & Engineering)

---
```
```
