# Part 3 – Regression-Based Business Insights & Model Interpretation

## Business Problem

The objective of this project is to identify the key factors associated with monthly sales performance across retail stores using regression analysis. The analysis supports leadership in making informed decisions regarding marketing investment, staffing, inventory management, customer experience, and regional performance.

---

# Dataset Description

Dataset Name:

- business_regression_data.xlsx

The dataset contains monthly performance information for retail stores, including operational, marketing, customer, and sales variables.

Total Records: **320**

Total Variables (Original Dataset): **14**

---

# Dependent Variable

- monthly_sales

---

# Independent Variables

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating

---

# Categorical Variables

- region
- store_type

---

# Data Preparation

To prepare the dataset for regression analysis:

- Created a separate **Prepared_Data** sheet.
- Preserved the original dataset without modification.
- Replaced missing values in the prepared dataset using column averages.
- Created dummy variables for the **region** variable.

Dummy Variables:

- Region_East
- Region_North
- Region_South

Reference Category:

- West

---

# Regression Approach

The following regression models were developed:

## Model 1

Simple Linear Regression

Dependent Variable:

- monthly_sales

Independent Variable:

- marketing_spend

R² = **0.1672**

---

## Model 2

Simple Linear Regression

Dependent Variable:

- monthly_sales

Independent Variable:

- footfall

R² = **0.7363**

---

## Model 3

Multiple Linear Regression

Dependent Variable:

- monthly_sales

Independent Variables:

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- Region_East
- Region_North
- Region_South

R² = **0.8372**

Adjusted R² = **0.8314**

---

# Model Comparison Summary

| Model | R² | Summary |
|------|------:|---------|
| Simple Regression (Marketing Spend) | 0.1672 | Weak explanatory power but statistically significant. |
| Simple Regression (Footfall) | 0.7363 | Strong predictor of monthly sales. |
| Multiple Regression | 0.8372 | Best-performing model with the highest explanatory power. |

---

# Final Model Selected

The **Multiple Linear Regression** model was selected because:

- It achieved the highest R² (0.8372).
- It explained approximately 83.7% of the variation in monthly sales.
- It included multiple operational and business drivers.
- It provides stronger support for business decision-making than the simple regression models.

---

# Business Recommendation

Based on the regression analysis, leadership should:

- Increase marketing investment where appropriate.
- Focus on increasing customer footfall.
- Maintain high inventory availability.
- Ensure adequate staffing during peak demand.
- Improve customer satisfaction and service quality.
- Plan operations effectively during holiday periods.

---

# Assumptions and Limitations

- Regression identifies statistical associations and does not prove causation.
- External factors such as local market conditions, promotions, weather, and economic trends were not included in the model.
- Results should be interpreted together with business knowledge.

---

# Repository Contents

```
part3_regression_insights/
│
├── data/
│   └── business_regression_data.xlsx
│
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
│
├── outputs/
│   ├── regression_summary.xlsx
│   ├── model_equations.md
│   └── final_recommendation.md
│
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
│
└── README.md
```

---

# Screenshots Included

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png

---

# Conclusion

The analysis indicates that **footfall, marketing spend, inventory availability, staff count, customer rating, holiday periods, competitor distance, and regional effects** are important factors associated with monthly sales. Among the evaluated models, the Multiple Linear Regression model provides the most comprehensive explanation of sales performance and is recommended for supporting business decisions.