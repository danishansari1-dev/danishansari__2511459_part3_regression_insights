# Regression-Based Business Insights & Model Interpretation

## 1. Business Problem Summary

A retail chain's leadership wants to understand what factors drive monthly sales performance across its stores, in order to inform decisions about marketing spend, inventory investment, discounting strategy, staffing, and which store types or regions to prioritize. This analysis uses regression to identify which factors are most strongly associated with `monthly_sales` and to provide an evidence-based recommendation — while being explicit about what the data can and cannot prove.

## 2. Dataset Description

- **Source:** `data/business_regression_data.xlsx`
- **Sheets:** `store_performance` (320 rows — 80 stores × 4 months, Jan–Apr 2025) and `data_dictionary` (field definitions)
- **No duplicate rows** were found. Missing values: `competitor_distance_km` (6 rows), `customer_rating` (8 rows) — both imputed with the column median in the cleaned dataset (see `analysis/regression_workbook.xlsx`, sheet `cleaned_data`).

### Variable Classification (Task 1)

| Variable | Type | Role |
|---|---|---|
| `store_id` | Identifier | Not useful as a regression predictor (unique label, not a measurable factor) |
| `month` | Date | Not used directly as a numeric predictor; informs the time span of the data |
| `region` | Categorical | Potential predictor (not used in final model — see below) |
| `store_type` | Categorical | **Used as dummy variables** in the final model |
| `marketing_spend` | Numerical | **Used in final model** |
| `footfall` | Numerical | **Used in final model and as a simple regression** |
| `avg_discount_pct` | Numerical | Tested — not significant on its own (R² < 0.01, p = 0.10); excluded from final model |
| `staff_count` | Numerical | **Excluded from final model** — highly correlated with `footfall` (r ≈ 0.92); including both would create multicollinearity |
| `inventory_availability_pct` | Numerical | **Used in final model** |
| `competitor_distance_km` | Numerical | Tested — no meaningful relationship with sales (r ≈ -0.11); needed missing-value cleaning; excluded from final model |
| `holiday_flag` | Binary | **Used in final model** |
| `customer_rating` | Numerical | Tested — no significant *simple* relationship with sales (p = 0.62), but became significant in a follow-up check after controlling for other variables (see `analysis/residual_analysis.md`); not included in the reported final model, but flagged for further investigation |
| `monthly_sales` | Numerical | **Dependent variable** |
| `monthly_profit` | Numerical | Deliberately **not used as a predictor** — it's a downstream consequence of sales, not an independent driver; using it would be circular |

**Variables needing cleaning/transformation:** `competitor_distance_km` and `customer_rating` (missing values imputed); `store_type` (converted into dummy variables); `region` (also categorical, available for dummy encoding but not included in the final model to keep it focused and interpretable — store type was the more business-relevant categorical split in this analysis).

## 3. Dependent and Independent Variables

- **Dependent variable:** `monthly_sales`
- **Final model independent variables:** `marketing_spend`, `footfall`, `inventory_availability_pct`, `holiday_flag` (numerical/binary), plus `store_Airport`, `store_Mall`, `store_Residential` (dummy variables; reference category = High Street)

## 4. Regression Approach

Three models were built, all with full formula-driven calculations in `analysis/regression_workbook.xlsx`:

1. **Simple regression — `monthly_sales ~ footfall`**
2. **Simple regression — `monthly_sales ~ marketing_spend`**
3. **Multiple regression — `monthly_sales ~ marketing_spend + footfall + inventory_availability_pct + holiday_flag + store_type (dummies)`**

All regression statistics (slope, intercept, R², standard errors, t-statistics, p-values) were computed using live Excel formulas (`SLOPE`, `INTERCEPT`, `RSQ`, `STEYX` for simple regressions; matrix algebra via `MMULT`/`MINVERSE`/`TRANSPOSE` array formulas for the multiple regression) — not hardcoded values — so the workbook recalculates if the underlying data changes. Every formula-derived number was cross-checked against an independent Python/NumPy/SciPy calculation and matches exactly.

## 5. Dummy Variable Approach

`store_type` (Airport, High Street, Mall, Residential) was converted into three dummy variables: `store_Airport`, `store_Mall`, `store_Residential`. **`High Street` was used as the reference category** (it had the lowest average sales among the four types) and deliberately excluded as a predictor to avoid the dummy variable trap (perfect multicollinearity from including all four category indicators alongside an intercept). Full explanation in `outputs/model_equations.md`.

## 6. Model Comparison Summary

| Model | R² | Adj. R² | Verdict |
|---|---|---|---|
| Simple: footfall | 0.7363 | — | Strong single-variable signal, narrow scope |
| Simple: marketing_spend | 0.1672 | — | Real but weak alone |
| **Multiple regression (final)** | **0.8222** | **0.8182** | **Selected as final model** |

Full comparison with significant variables and business usefulness notes: `analysis/model_comparison.md` and `outputs/regression_summary.xlsx`.

## 7. Final Model Selected

The **multiple regression model** was selected because it explains substantially more sales variation (R² = 0.82) than either simple model, and lets leadership weigh multiple real business levers against each other simultaneously. Full equation and coefficient-by-coefficient explanation: `outputs/model_equations.md`.

## 8. Business Recommendation

Footfall, inventory availability, and marketing spend all show a statistically significant, positive association with monthly sales; store type also matters structurally (Airport stores outperform, Residential stores underperform, relative to the High Street baseline). The full recommendation — including which variables to act on, which to treat cautiously, and why this is association rather than proof of causation — is in `outputs/final_recommendation.md`.

## 9. Assumptions and Limitations

- `staff_count` was excluded from the final model due to high correlation with `footfall` (r ≈ 0.92), so this model cannot be used to evaluate staffing decisions directly.
- `monthly_profit` was excluded as a predictor since it is a downstream consequence of sales rather than an independent driver.
- Missing values in `competitor_distance_km` and `customer_rating` were imputed with the column median.
- The dataset spans only 4 months (Jan–Apr 2025) for 80 stores; longer-term seasonal effects beyond this window are not captured.
- `store_Mall` (p = 0.079) and `holiday_flag` (p = 0.048) are statistically weaker findings and should be treated with more caution than the other coefficients.
- Regression shows association, not causation — see `outputs/final_recommendation.md` for a full discussion of why (reverse causality, omitted variables, observational rather than experimental data).

## 10. Screenshots

| File | Shows |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression output (footfall model) |
| `screenshots/multiple_regression_output.png` | Multiple regression coefficient table |
| `screenshots/residuals_preview.png` | Top 5 positive and negative residuals |
| `screenshots/model_comparison_preview.png` | Model comparison table |

## 11. Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
