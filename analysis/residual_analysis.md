# Residual Analysis

This analysis uses the **final model** (multiple regression: `monthly_sales ~ marketing_spend + footfall + inventory_availability_pct + holiday_flag + store_type dummies`). Predicted sales and residuals for every record are calculated with live formulas in `analysis/regression_workbook.xlsx` (sheet: `predictions_residuals`). A screenshot of the top and bottom records is saved at `screenshots/residuals_preview.png`.

**Residual = Actual monthly_sales − Predicted monthly_sales**

A positive residual means the model under-predicted that store-month (actual sales were higher than the model expected). A negative residual means the model over-predicted (actual sales were lower than expected).

## Top 5 Largest Positive Residuals (Model Under-Predicts)

| Store ID | Month | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|---|---|---|---|---|---|---|
| STR-1030 | 2025-02 | West | Residential | ₹820,519.04 | ₹712,398.46 | +₹108,120.58 |
| STR-1028 | 2025-04 | East | Mall | ₹713,611.16 | ₹613,662.17 | +₹99,948.99 |
| STR-1073 | 2025-03 | East | Residential | ₹813,316.71 | ₹717,660.26 | +₹95,656.45 |
| STR-1050 | 2025-04 | North | Residential | ₹735,786.64 | ₹640,233.87 | +₹95,552.77 |
| STR-1059 | 2025-02 | West | Residential | ₹723,305.11 | ₹629,561.43 | +₹93,743.68 |

## Top 5 Largest Negative Residuals (Model Over-Predicts)

| Store ID | Month | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|---|---|---|---|---|---|---|
| STR-1009 | 2025-01 | North | Residential | ₹641,865.03 | ₹739,848.01 | -₹97,982.98 |
| STR-1007 | 2025-02 | West | Mall | ₹800,451.94 | ₹898,558.92 | -₹98,106.98 |
| STR-1012 | 2025-01 | West | Residential | ₹595,467.60 | ₹710,826.41 | -₹115,358.81 |
| STR-1023 | 2025-02 | South | Mall | ₹627,171.90 | ₹747,339.36 | -₹120,167.46 |
| STR-1017 | 2025-03 | West | High Street | ₹685,379.08 | ₹854,894.20 | -₹169,515.12 |

## What These Residuals May Mean in Business Terms

**Positive residuals (under-prediction):** Four of the five largest positive residuals are **Residential** stores. This suggests the model's `store_Residential` coefficient (-₹17,051 vs. the High Street baseline) may be slightly too pessimistic for some Residential locations — these particular stores are outperforming what their marketing spend, footfall, inventory, and holiday status alone would predict. A closer look shows these same stores also carry **high customer ratings (4.0–4.8 out of 5)** — a variable not included in the model. This points to customer satisfaction as a plausible unmodeled driver of extra sales at these specific locations.

**Negative residuals (over-prediction):** The largest negative residual belongs to a **High Street** store, plus two more Residential and two Mall stores. Three of these (STR-1012, STR-1017, and to a lesser extent the others) have **noticeably lower customer ratings (3.2–3.6)** than the positive-residual group. This is the mirror image of the pattern above: stores with weaker customer experience appear to underperform relative to what their footfall, marketing, and inventory numbers alone would suggest.

## Is the Model Under- or Over-Predicting Certain Types of Stores?

- **Residential stores appear in both extremes** (4 of 5 largest positive residuals, 2 of 5 largest negative residuals), which suggests the issue is not that the `store_Residential` coefficient is wrong on average — the average residual by store type is approximately zero by construction (the dummy coefficients absorb the average type-level effect) — but that **within** Residential stores, there is more unexplained variation than the model's other categories show in this sample.
- **Customer rating is the most visible unmodeled pattern**: high-rated stores tend toward positive residuals (under-predicted), low-rated stores toward negative residuals (over-predicted). This was deliberately excluded from the final model because the simple regression of `monthly_sales` on `customer_rating` alone showed essentially no linear relationship (R² < 0.001, p = 0.62) — but that earlier finding was about a *bivariate* relationship before controlling for other factors. The residual pattern here suggests customer rating might still carry some explanatory power *after* controlling for footfall, marketing, and the other model variables, and could be worth testing as an addition in a future iteration of this model.
- This is a useful caution for leadership: the model's predictions should be treated as a baseline expectation, not a precise forecast for any individual store, especially for Residential locations where the spread of residuals is widest.
