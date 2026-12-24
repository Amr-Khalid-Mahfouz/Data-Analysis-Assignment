# Multiple Linear Regression Analysis: Labor Hours Prediction

## 1. Model Overview
We applied **Multiple Linear Regression** to predict **Labor Hours** based on the following independent variables:
* Car age
* Service type
* Technician level
* Service center

## 2. Model Performance
The model achieved an **$R^2$ of $95.64\%$**, indicating that the independent variables explain $95.64\%$ of the variation in Labor Hours.

## 3. Coefficient Analysis & Statistical Significance
We analyzed the coefficient table to understand the direction and magnitude of each variable's effect, using P-values with a significance level of $\alpha = 0.05$ to identify statistically significant predictors.

* **Service Categories:** *Body Paint*, *Clutch Replacement*, and *Suspension Repair* had the largest positive coefficients among the service types.
* **Non-Significant Variable (Port Said - El Sharq):** Most variables were statistically significant; however, **Port Said - El Sharq** was not ($p = 0.2066 > 0.05$).

### Retention Rationale
Although Port Said - El Sharq exceeded the $0.05$ significance threshold, we decided to retain it in the model because removing it reduced the overall $R^2$. 

> **Key Takeaway:** Model selection should not rely solely on individual P-values; overall model performance and explanatory power must also be considered. Therefore, Port Said - El Sharq was kept to preserve the model's explanatory strength, while acknowledging that its individual coefficient is not statistically significant.

## 4. Sample Prediction
Using the regression equation, we calculated a prediction for the following scenario:
* **Car Age:** 6 years
* **Service Type:** Wheel Alignment
* **Technician Level:** Master
* **Service Center:** Cairo - Shubra Center

**Predicted Labor Hours:** Approximately **0.6895 hours**