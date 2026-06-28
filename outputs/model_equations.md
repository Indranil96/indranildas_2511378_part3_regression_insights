# Model Equations

## Overview

This document presents the regression equations developed during the analysis and explains how the variables contribute to predicting monthly sales.

---

# Simple Linear Regression Model 1

## Dependent Variable
- monthly_sales

## Independent Variable
- marketing_spend

### Regression Equation

monthly_sales = Intercept + (1.1979 × marketing_spend)

### Interpretation

- Every one-unit increase in marketing spend is associated with an average increase of approximately **1.20 units** in monthly sales.
- Marketing spend is statistically significant (p-value < 0.001).

---

# Simple Linear Regression Model 2

## Dependent Variable
- monthly_sales

## Independent Variable
- footfall

### Regression Equation

monthly_sales = 446410.58 + (35.6780 × footfall)

### Interpretation

- Every additional customer entering the store is associated with an increase of approximately **35.68 units** in monthly sales.
- Footfall is highly significant (p-value < 0.001).

---

# Multiple Linear Regression Model

## Final Regression Equation

monthly_sales =
113988.37
+ (1.1979 × marketing_spend)
+ (27.9795 × footfall)
− (54815.85 × avg_discount_pct)
+ (3121.16 × staff_count)
+ (2872.70 × inventory_availability_pct)
− (3178.45 × competitor_distance_km)
+ (14681.94 × holiday_flag)
+ (9951.67 × customer_rating)
− (23173.95 × Region_East)
− (10798.05 × Region_North)
− (832.94 × Region_South)

---

# Coefficient Interpretation

| Variable | Business Interpretation |
|----------|-------------------------|
| marketing_spend | Higher marketing investment is associated with higher monthly sales. |
| footfall | Increased customer visits strongly improve sales performance. |
| avg_discount_pct | Higher discounts show a negative coefficient, but the variable is not statistically significant in this model. |
| staff_count | Stores with more staff generally achieve higher sales. |
| inventory_availability_pct | Better inventory availability is associated with increased sales. |
| competitor_distance_km | Stores farther from competitors tend to have higher sales because the coefficient is negative for distance to competitors. |
| holiday_flag | Holiday periods are associated with higher sales. |
| customer_rating | Better customer ratings are positively associated with sales. |
| Region_East | East region stores differ from the reference category after controlling for other variables. |
| Region_North | Difference from reference category is not statistically significant. |
| Region_South | Difference from reference category is not statistically significant. |

---

# Dummy Variable Explanation

Dummy variables were created for the **region** categorical variable.

The following dummy variables were used:

- Region_East
- Region_North
- Region_South

## Reference Category

The **West** region was selected as the reference category.

This avoids the dummy variable trap and allows the regression model to compare the remaining regions against West.

---

# Final Model Selection

The Multiple Linear Regression model was selected as the final model because:

- It achieved the highest R² (0.8372).
- It explains substantially more variation in monthly sales than either simple regression model.
- It incorporates multiple business drivers instead of relying on a single predictor.
- It provides more useful insights for management decision-making.