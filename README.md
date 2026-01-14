
# Car Price Prediction using Linear, Ridge and Lasso Regression

## Project Overview:
Predicting car prices accurately is a crucial task for automobile manufacturers, dealers, and customers. This project focuses on predicting the selling price of cars** based on multiple technical and categorical features using Regression-based Machine Learning models.

The objective is to understand key factors influencing car prices and build a model that can estimate prices reliably for business decision-making.

## Problem Statement:
Using automobile specifications and brand-related features, build a machine learning regression model to predict car prices.

* **Target Variable:** `Price`
* **Business Objective:** Enable data-driven pricing strategies for automobiles

---

**Key Details:**

* Records: ~200+ cars
* Features: Numerical and categorical variables including engine size, horsepower, mileage, fuel type, body type, and brand
* Target: Car Price

> Note: The dataset is commonly used for academic and learning purposes.

---

## Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib & Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Approach & Methodology

1. **Data Understanding**

   * Reviewed dataset structure and feature descriptions
   * Identified numerical and categorical variables

2. **Data Cleaning & Preprocessing**

   * Handled missing and inconsistent values
   * Converted categorical variables using dummy encoding
   * Scaled numerical features where required

3. **Exploratory Data Analysis (EDA)**

   * Analyzed price distribution
   * Studied correlations between car features and price
   * Identified key price-driving variables

4. **Feature Engineering**

   * Removed multicollinearity using correlation analysis and VIF
   * Selected statistically significant predictors

5. **Model Building**

   * Built regression models (Linear, Ridge, Lasso)
   * Trained models on processed data
   * Compared performance across models

6. **Model Evaluation**

   * R² Score
   * Adjusted R²
   * RMSE (Root Mean Squared Error)
   * Residual analysis

7. **Business Interpretation**

   * Interpreted regression coefficients
   * Identified factors contributing most to car pricing
   * Converted model outputs into business insights

---

## Key Insights:

* Engine size and horsepower have a strong positive impact on car price
* Brand and car type significantly influence pricing
* Fuel efficiency (mpg) shows an inverse relationship with price
* Premium features and higher performance specifications drive higher prices

---

## Model Performance:

* Regression models provided strong predictive performance
* Linear Regression offered high interpretability
* Ridge and Lasso helped manage multicollinearity
* R² score indicated good explanatory power of selected features


---

Conclusion:
This project demonstrates how regression techniques can be effectively applied to predict car prices and uncover important business drivers. The model not only delivers reliable predictions but also provides actionable insights that support pricing and product strategy decisions.

---

Author

Mohan Chand Kommalapati

Aspiring Data Scientist | Machine Learning Enthusiast