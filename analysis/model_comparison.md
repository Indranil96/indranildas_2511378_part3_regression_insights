# Model Comparison

## Business Objective

The objective of this analysis is to identify the factors that have the strongest relationship with monthly sales and determine which regression model provides the best business insights for decision-making.

---

## Model 1: Simple Linear Regression (Marketing Spend)

- **Dependent Variable:** monthly_sales
- **Independent Variable:** marketing_spend
- **R-squared:** 0.1672
- **Significant Variable:** marketing_spend (p-value < 0.001)

### Business Interpretation

Marketing spend has a positive and statistically significant relationship with monthly sales. However, this model explains only about 16.72% of the variation in monthly sales, indicating that marketing spend alone is not sufficient to explain sales performance.

---

## Model 2: Simple Linear Regression (Footfall)

- **Dependent Variable:** monthly_sales
- **Independent Variable:** footfall
- **R-squared:** 0.7363
- **Significant Variable:** footfall (p-value < 0.001)

### Business Interpretation

Footfall has a strong positive relationship with monthly sales and explains approximately 73.63% of the variation in sales. This model performs substantially better than the marketing spend model.

---

## Model 3: Multiple Linear Regression

### Dependent Variable

- monthly_sales

### Independent Variables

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

### Model Performance

- **R-squared:** 0.8372
- **Adjusted R-squared:** 0.8314
- **Overall Model Significance:** p-value < 0.001

### Significant Variables

- marketing_spend
- footfall
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- Region_East

### Variables with Limited Statistical Significance

- avg_discount_pct
- Region_North
- Region_South

---

# Model Comparison Summary

| Model | R² | Business Usefulness |
|------|------|----------------------|
| Simple Regression (Marketing Spend) | 0.1672 | Useful for understanding the impact of marketing spend but explains limited sales variation. |
| Simple Regression (Footfall) | 0.7363 | Strong predictor of monthly sales and useful for operational planning. |
| Multiple Regression | 0.8372 | Best performing model. Explains the highest proportion of sales variation and provides the strongest support for business decision-making. |

---

# Limitations

- Regression identifies statistical associations but does not establish causation.
- External business factors such as local competition, economic conditions, promotions, and customer preferences may also influence sales.
- Dummy variables simplify categorical information and may not capture all regional differences.

---

# Final Conclusion

The Multiple Linear Regression model is selected as the final model because it provides the highest explanatory power (R² = 0.8372) and incorporates multiple business drivers. This model offers the most reliable insights for supporting business decisions related to sales performance.