# Final Recommendation: Drivers of Monthly Sales

## Which Factors Appear Most Strongly Associated With Monthly Sales?

Based on the final multiple regression model (R² = 0.82, n = 320 store-months), four factors show a statistically significant, positive association with monthly sales, in descending order of practical impact per unit:

1. **Footfall** — the strongest driver. Each additional monthly visitor is associated with ~₹33.35 more in sales (p < 0.0001).
2. **Inventory availability** — each 1 percentage point increase in product availability is associated with ~₹3,130 more in sales (p < 0.0001).
3. **Marketing spend** — each additional ₹1 of spend is associated with ~₹1.17 more in sales (p < 0.0001).
4. **Store type** — Airport stores significantly outsell High Street stores (+₹22,394, p = 0.017); Residential stores significantly undersell High Street stores (-₹17,051, p = 0.005).

**Holiday timing** shows a positive association (+₹13,276) but only narrowly clears the conventional significance threshold (p = 0.048) and should be treated as a softer signal than the four factors above.

## Which Variables Should Leadership Focus On?

**Footfall and inventory availability** are the two variables with both the strongest statistical backing and the largest practical effect sizes in this model. Leadership actions that plausibly move these — local promotions or footfall-driving initiatives, and operational fixes to keep shelves stocked — have the clearest evidence behind them in this dataset.

**Marketing spend** is also solidly significant and directly actionable (it's a budget lever leadership controls directly), even though its per-rupee effect is smaller than footfall's per-visitor effect.

**Store type differences** are worth strategic attention: the data suggests Airport locations have a structural advantage and Residential locations a structural disadvantage, independent of how well each individual store is run on marketing/inventory/footfall. This is useful for setting realistic performance expectations and prioritizing where to open new stores, though it should not be read as "Residential stores are poorly managed" — see limitations below.

## Which Variables Should Not Be Over-Interpreted?

- **`store_Mall`** (p = 0.079) does not clear the standard 0.05 significance threshold. The data is suggestive that Mall stores may sell somewhat more than High Street stores, but this should not be presented to leadership as a confirmed effect.
- **`holiday_flag`** (p = 0.048) is significant, but only just. Treat the ₹13,276 estimate as a rough, lower-confidence figure rather than a precise planning number.
- **`avg_discount_pct` and `customer_rating`**, tested in early exploration (see README.md and `analysis/regression_workbook.xlsx`), showed no meaningful linear relationship with sales on their own (R² < 0.01 each, p > 0.10 and p > 0.6 respectively) and were excluded from the final model on that basis. However, the residual analysis (`analysis/residual_analysis.md`) found that `customer_rating` becomes statistically significant (p ≈ 0.01) once footfall, marketing, inventory, holidays, and store type are controlled for — meaning it may still matter, just not as a simple standalone relationship. This is flagged as a direction for further analysis, not a confirmed finding to act on yet.
- **`competitor_distance_km`** showed essentially no relationship with sales in this dataset and was not pursued further.

## What Business Action Would We Recommend?

1. **Prioritize footfall-driving initiatives and inventory reliability** over other levers, since these show the strongest, most reliable association with sales in this data.
2. **Continue funding marketing spend**, but recognize that its effect, while real, is smaller per rupee than footfall or inventory gains — a useful input for relative budget allocation, not a reason to abandon marketing.
3. **Factor store type into performance expectations and site-selection strategy**: don't judge a Residential store manager by the same sales benchmark as an Airport store manager without adjusting for this structural baseline difference.
4. **Investigate customer experience as a possible additional lever**, given the residual-analysis signal, before committing budget to it — this needs a dedicated follow-up analysis, not immediate action.

## Risks and Limitations Leadership Should Keep in Mind

- **Multicollinearity risk excluded from the model:** `footfall` and `staff_count` are highly correlated (r ≈ 0.92) in this dataset. `staff_count` was deliberately left out of the final model to avoid unstable coefficient estimates, which means **this model cannot be used to evaluate staffing decisions** — a separate, dedicated analysis would be needed for that.
- **`monthly_profit` was excluded as a predictor** even though it correlates strongly with sales, because profit is largely a downstream consequence of sales rather than an independent driver — including it would have been circular reasoning, not a genuine causal lever.
- **Sample size and time span:** 320 store-months across only 4 calendar months (Jan–Apr 2025) for 80 stores. Seasonal patterns beyond this window are not captured.
- **Missing data:** `competitor_distance_km` (6 rows) and `customer_rating` (8 rows) had missing values, imputed with the column median for the cleaned dataset; this is a reasonable approximation but introduces minor uncertainty in any model that uses those columns.
- **The store_Mall coefficient and the holiday_flag coefficient are statistically fragile** (see above) and should not anchor major decisions on their own.

## Why Does Regression Show Association, Not Causation?

Regression coefficients describe how sales *move together with* each predictor in the observed data — they do not prove that changing one variable *causes* the change in sales, for several reasons relevant here:

- **Reverse causality is plausible for some variables.** For example, well-performing stores might receive *more* marketing budget *because* they're already successful, rather than marketing causing the success — the direction of cause and effect is not settled by the regression alone.
- **Omitted variables may drive both the predictor and sales.** A store's location quality, local economic conditions, or management quality could simultaneously boost footfall, justify more marketing spend, and increase sales — making the predictors look like causes of sales when they're really fellow effects of a common underlying factor.
- **The data is observational, not experimental.** No store was randomly assigned a marketing budget or inventory level to test the effect in isolation; managers presumably chose these levels based on store conditions, which can introduce systematic bias into the coefficients.
- **Store type is fixed, not manipulable.** A High Street store cannot be "changed into" an Airport store to test the +₹22,394 effect directly — the dummy coefficient describes an average difference between groups of stores that may differ in many other unmeasured ways too.

For these reasons, this analysis should be used to **prioritize hypotheses for action and further testing** (e.g., a controlled pilot increasing inventory availability at a sample of stores) rather than as final proof that any single lever, pulled in isolation, will produce the exact dollar effect estimated here.
