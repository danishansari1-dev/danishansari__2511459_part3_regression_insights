# Model Comparison

Three regression models were built to understand what drives `monthly_sales` across stores. All raw output and live formulas are in `analysis/regression_workbook.xlsx`; a clean summary table is in `outputs/regression_summary.xlsx` and `screenshots/model_comparison_preview.png`.

## Model 1: Simple Regression — Footfall

| Item | Detail |
|---|---|
| **Model name** | Simple Regression: Footfall |
| **Variables used** | Dependent: `monthly_sales`. Independent: `footfall` |
| **R-squared** | 0.7363 |
| **Significant variables** | `footfall` (p < 0.0001) — highly significant |
| **Business usefulness** | Footfall alone explains nearly 74% of the variation in monthly sales — a strong single-variable signal. Useful as a quick diagnostic ("are we getting enough people through the door?") but doesn't tell leadership *why* footfall varies or what to do about marketing, inventory, or staffing. |
| **Limitations** | Ignores every other driver (marketing, inventory, store type, holidays). Cannot be used alone to evaluate a marketing spend decision, since marketing isn't in the model. |

## Model 2: Simple Regression — Marketing Spend

| Item | Detail |
|---|---|
| **Model name** | Simple Regression: Marketing Spend |
| **Variables used** | Dependent: `monthly_sales`. Independent: `marketing_spend` |
| **R-squared** | 0.1672 |
| **Significant variables** | `marketing_spend` (p < 0.0001) — statistically significant, but weak in explanatory power |
| **Business usefulness** | Confirms marketing spend has a real, non-zero association with sales, but on its own explains only ~17% of the variation — far too little to use as the sole basis for a marketing budget decision. |
| **Limitations** | A large amount of sales variation is left unexplained; the simple model can't separate marketing's effect from footfall, inventory, or store-type effects that may be correlated with marketing spend. |

## Model 3: Multiple Regression (Final Model)

| Item | Detail |
|---|---|
| **Model name** | Multiple Regression (Final Model) |
| **Variables used** | Dependent: `monthly_sales`. Independent: `marketing_spend`, `footfall`, `inventory_availability_pct`, `holiday_flag`, `store_Airport`, `store_Mall`, `store_Residential` (dummies; reference category = High Street) |
| **R-squared** | 0.8222 (Adjusted R-squared: 0.8182) |
| **Significant variables** | `marketing_spend`, `footfall`, `inventory_availability_pct` (all p < 0.0001); `holiday_flag` (p = 0.048, just inside the conventional 0.05 threshold); `store_Airport` (p = 0.017); `store_Residential` (p = 0.005). **`store_Mall` is NOT significant at the 0.05 level** (p = 0.079). |
| **Business usefulness** | This is the most useful model for decision-making. It explains ~82% of sales variation and — critically — lets leadership compare the practical size of each lever side by side (e.g., is an extra ₹1 of marketing spend worth more or less than a 1-point gain in inventory availability?) while holding the other factors constant. |
| **Limitations** | `footfall` and `staff_count` are highly correlated in the underlying data (r ≈ 0.92); `staff_count` was deliberately excluded from this model to avoid multicollinearity, which means the model cannot speak to staffing decisions directly. The model is associational, not causal (see `outputs/final_recommendation.md`). The `store_Mall` effect should not be treated as a confirmed difference from High Street stores given its p-value. |

## Overall Comparison

| Model | R² | Adj. R² | Predictors | Verdict |
|---|---|---|---|---|
| Simple: Footfall | 0.7363 | — | 1 | Strong single-variable signal, but narrow |
| Simple: Marketing Spend | 0.1672 | — | 1 | Real but weak alone |
| **Multiple Regression (Final)** | **0.8222** | **0.8182** | 7 (incl. 3 dummies) | **Selected as final model** — best balance of explanatory power and business actionability |

The multiple regression model is selected as the final model because it captures the leading numerical drivers leadership is actually considering (marketing, inventory, holidays) together with structural store-type differences, while the simple models each look at the problem through only one lens.
