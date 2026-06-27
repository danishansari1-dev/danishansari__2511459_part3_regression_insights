# Model Equations

## Dummy Variable Approach

`store_type` has four categories: **Airport, High Street, Mall, Residential**. Three dummy variables were created — `store_Airport`, `store_Mall`, `store_Residential` — each equal to 1 if the store is that type and 0 otherwise.

**`store_High Street` was deliberately excluded** and used as the **reference category**. Including all four dummies together with an intercept would create perfect multicollinearity (the "dummy variable trap"), since the four dummy columns would always sum to exactly 1 for every row — making it impossible for the regression to uniquely solve for separate effects of the intercept and all four categories at once. By dropping one category, the intercept represents the baseline (High Street) and each remaining dummy coefficient represents the *difference* from that baseline.

High Street was chosen as the reference category because it had the lowest average monthly sales among the four store types in this dataset, which makes the other three dummy coefficients easy to read as "how much more do these other store types sell than the weakest-performing category."

## Simple Regression Equations

**Model 1 — Footfall:**
```
monthly_sales = 446,410.58 + 35.6780 × footfall
```
- R² = 0.7363, p < 0.0001
- Interpretation: each additional monthly visitor is associated with ~₹35.68 more in monthly sales.

**Model 2 — Marketing Spend:**
```
monthly_sales = 560,777.35 + 2.1296 × marketing_spend
```
- R² = 0.1672, p < 0.0001
- Interpretation: each additional ₹1 of marketing spend is associated with ~₹2.13 more in monthly sales, but this simple model captures only a small share of overall sales variation.

## Multiple Regression Equation (Final Model)

```
monthly_sales = 117,844.70
              + 1.1692 × marketing_spend
              + 33.3501 × footfall
              + 3,130.41 × inventory_availability_pct
              + 13,276.12 × holiday_flag
              + 22,394.34 × store_Airport
              + 11,575.01 × store_Mall
              - 17,051.22 × store_Residential
```
(Reference category for store type: **High Street**. R² = 0.8222, Adjusted R² = 0.8182, n = 320.)

### Explanation of Each Coefficient

| Term | Value | Business Meaning |
|---|---|---|
| Intercept | 117,844.70 | The model's baseline prediction for a High Street store with zero marketing spend, zero footfall, 0% inventory availability, and no holiday effect. This combination doesn't occur in real data — it's a mathematical anchor point, not a realistic scenario on its own. |
| marketing_spend | +1.1692 | Each additional ₹1 of monthly marketing spend is associated with ~₹1.17 more in monthly sales, holding footfall, inventory, holiday timing, and store type constant. Statistically very significant (p < 0.0001). |
| footfall | +33.3501 | Each additional visitor per month is associated with ~₹33.35 more in monthly sales, holding other factors constant. This is the single strongest numerical driver in the model (p < 0.0001). |
| inventory_availability_pct | +3,130.41 | Each 1 percentage point increase in product availability is associated with ~₹3,130 more in monthly sales, holding other factors constant (p < 0.0001). |
| holiday_flag | +13,276.12 | A store-month with a meaningful holiday effect is associated with ~₹13,276 more in sales than a similar non-holiday month. Statistically significant, but only just (p = 0.048) — the weakest of the numerical predictors. |
| store_Airport | +22,394.34 | Airport stores sell ~₹22,394 more per month than High Street stores (the reference category), holding marketing, footfall, inventory, and holiday effects constant (p = 0.017). |
| store_Mall | +11,575.01 | Mall stores sell ~₹11,575 more than High Street stores on average — but this is **not statistically significant** at the conventional 0.05 level (p = 0.079), so this difference should be treated as suggestive, not confirmed. |
| store_Residential | -17,051.22 | Residential stores sell ~₹17,051 **less** per month than High Street stores, holding other factors constant (p = 0.005, statistically significant). |

## Final Model Selected

The **multiple regression model** is the final model selected for business use.

### Reason for Selection

1. It explains substantially more of the variation in sales (R² = 0.82) than either simple regression alone (R² = 0.74 and 0.17 respectively).
2. It lets leadership compare multiple business levers — marketing spend, footfall, inventory availability, holiday timing, and store type — side by side, holding the others constant, which is what's actually needed to weigh competing investment options (e.g., "is a 1-point gain in inventory availability worth more than an equivalent rupee of extra marketing spend?").
3. It explicitly separates the effect of store type from other operational factors, surfacing a real structural insight (Residential stores underperform High Street stores even after accounting for their footfall and marketing) that a simple regression cannot reveal.
