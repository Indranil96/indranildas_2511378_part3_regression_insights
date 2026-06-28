# Residual Analysis

## Objective

Residual analysis was performed to evaluate how well the final multiple regression model predicts monthly sales. Residuals were calculated as:

**Residual = Actual Monthly Sales − Predicted Monthly Sales**

A positive residual indicates that actual sales were higher than predicted, while a negative residual indicates that actual sales were lower than predicted.

---

## Model Used

The final multiple regression model included the following predictors:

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

Dependent Variable:

- monthly_sales

---

## Residual Interpretation

The residual output shows that the model predicts monthly sales reasonably well for most stores. However, some observations have relatively large positive or negative residuals.

### Largest Positive Residuals

The records with the largest positive residuals represent stores where actual sales were much higher than the model predicted.

Possible business reasons include:

- Exceptional promotional campaigns
- Local events increasing customer demand
- Strong customer loyalty
- Seasonal demand not fully captured by the model

---

### Largest Negative Residuals

The records with the largest negative residuals represent stores where actual sales were much lower than predicted.

Possible business reasons include:

- Temporary operational issues
- Stock shortages
- Local competition
- External economic conditions
- Store-specific factors not included in the dataset

---

## Business Interpretation

The presence of both positive and negative residuals suggests that although the model explains a large proportion of sales variation (R² = 0.8372), additional business factors influence store performance.

The model may slightly over-predict sales for some stores and under-predict sales for others. This is expected in real-world business data because not every factor affecting sales is included in the regression model.

---

## Conclusion

Residual analysis indicates that the multiple regression model provides a good overall fit while still leaving some unexplained variation. The model is suitable for supporting business decisions, but predictions should always be interpreted alongside business knowledge and operational context.