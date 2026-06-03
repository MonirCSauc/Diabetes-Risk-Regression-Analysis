# Diabetes Risk Prediction using Regression Analysis

## 📌 Project Overview

This project uses **multiple linear regression** to predict a continuous **diabetes risk score** based on lifestyle behaviors, demographic factors, and medical history.

The goal is not only to build a predictive model, but also to understand which health and lifestyle indicators are associated with higher diabetes risk. The project follows a structured regression modeling process, including data preparation, feature engineering, model fitting, assumption checking, multicollinearity analysis, model refinement, and outlier detection.

## 🎯 Research Question

Can we approximately predict a person's diabetes risk score using lifestyle behaviors, medical measurements, and demographic information?

## 📊 Dataset Description

The dataset used in this project is titled **Diabetes and LifeStyle Dataset**. It contains:

- **97,297 observations**
- **31 variables**
- No missing values
- No duplicate values

The dataset includes demographic, lifestyle, and clinical variables related to diabetes risk. :contentReference[oaicite:0]{index=0}

## 🧾 Features Used

### Demographic Variables

- Age
- Gender
- Ethnicity
- Education level
- Income level
- Employment status

### Lifestyle Variables

- Smoking status
- Alcohol consumption per week
- Physical activity minutes per week
- Diet score
- Sleep hours per day
- Screen time hours per day

### Medical and Clinical Variables

- BMI
- Waist-to-hip ratio
- Blood pressure
- Heart rate
- Cholesterol levels
- Glucose levels
- Insulin level
- HbA1c
- Family history of diabetes
- Hypertension history
- Cardiovascular history

### Target Variable

- `diabetes_risk_score`

This is the continuous response variable that the regression models attempt to predict.

## 🛠️ Data Preprocessing

Before fitting the regression models, several preprocessing steps were applied:

1. Checked for missing values and duplicates.
2. Encoded categorical variables using one-hot encoding.
3. Dropped one category from each categorical variable to avoid the dummy variable trap.
4. Standardized predictors using `StandardScaler`.
5. Checked multicollinearity using correlation plots and Variance Inflation Factor — VIF.

## 📈 Modeling Approach

### 1. Baseline OLS Regression

The first model was fitted using **Ordinary Least Squares — OLS** regression.

The model achieved a very high adjusted R², but many predictors appeared statistically insignificant. This suggested the presence of multicollinearity, where correlated predictors inflate standard errors and make individual coefficient interpretation less reliable.

### 2. Multicollinearity Analysis

To formally check multicollinearity, the **Variance Inflation Factor — VIF** was calculated for each predictor.

Most predictors had low VIF values, but some variables showed moderate to high multicollinearity, especially:

- LDL cholesterol
- Total cholesterol
- HbA1c
- Income level Middle
- Glucose postprandial

LDL cholesterol had a VIF above 10, while total cholesterol was close to 10. This confirmed that some lipid-related and glucose-related variables were highly correlated.

### 3. Principal Components Regression — PCR

Because of the multicollinearity issue, **Principal Components Regression — PCR** was applied.

PCR combines:

- Principal Component Analysis — PCA
- Linear Regression

The model used **30 principal components**, which helped reduce multicollinearity by transforming the original correlated predictors into orthogonal components.

PCR improved numerical stability while preserving the strong predictive ability of the original regression model.

## ✅ Model Diagnostics

Several diagnostic checks were performed to validate the regression assumptions.

### Normality of Residuals

A Q-Q plot of studentized residuals was used to check normality. The residuals mostly followed the theoretical normal line, with some deviations in the tails.

### Linearity and Constant Variance

Studentized residuals were plotted against fitted values. The residuals were mostly centered around zero, but some patterns and outliers were visible.

### Residuals vs Predictors

Residual plots against individual predictors showed that some variables had noticeable linear or non-linear patterns. This indicated that the model did not fully capture all relationships in the data.

## 🔧 Model Refinement

To improve model validity, some predictors were removed because they showed systematic residual patterns or limited explanatory value.

Removed variables included:

- Sleep hours per day
- Waist-to-hip ratio
- Gender Other
- Ethnicity Other
- Education level No formal
- Income level Low

After refinement, response transformations were also tested, including:

- Square root transformation
- Log transformation
- Fourth-root transformation

However, these transformations did not fully fix the residual normality issue.

## 🚨 Outlier Detection

Outliers were detected using internally studentized residuals.

Observations were classified as:

- Potential outliers if `|studentized residual| > 2`
- Extreme outliers if `|studentized residual| > 3`

A total of **1,037 influential observations** were removed, representing about **1.07%** of the dataset.

After removing these influential observations, the residuals became more consistent and closer to normal.

## 📌 Key Findings

- The baseline OLS model had a very high overall fit.
- Multicollinearity affected the reliability of individual coefficient interpretation.
- PCR improved model stability by using orthogonal principal components.
- Some residual patterns and heteroscedasticity remained even after refinement.
- Removing influential observations improved the diagnostic behavior of the model.
- The diabetes risk score can be predicted reasonably well using lifestyle and clinical variables, but the model still has limitations.

## 🧠 Conclusion

This project showed that diabetes risk can be modeled using regression techniques based on lifestyle, demographic, and clinical predictors.

The OLS model provided strong predictive performance, but multicollinearity made some coefficient estimates unstable. PCR helped address this issue by transforming correlated predictors into principal components. After additional diagnostic checks and outlier removal, the model became more consistent.

However, PCR reduces direct interpretability because the model works in component space rather than directly on the original variables. Future improvements could include robust regression, weighted least squares, generalized additive models, ridge regression, or elastic net regression.

## 🚀 Future Work

Possible improvements include:

- Compare PCR with Ridge Regression and Elastic Net.
- Use robust regression to handle outliers more effectively.
- Apply weighted least squares to address heteroscedasticity.
- Try non-linear models such as Random Forest, XGBoost, or Generalized Additive Models.
- Improve interpretability using feature importance or SHAP values.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Seaborn
- Multiple Linear Regression
- Principal Components Regression
- Variance Inflation Factor
- Residual Diagnostics

## 👥 Authors

- Ahmed M. Monir
- Beshoy M. Botros  
