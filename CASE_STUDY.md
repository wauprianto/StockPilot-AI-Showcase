# Case study · Forecast, replenish, reconcile
## Studi kasus · Prediksi, perencanaan persediaan dan rekonsiliasi

All figures in this case are independently constructed fictional examples. They are not an extract from a private shop, a model benchmark or live StockPilot output.

## 1. Evaluate a demand forecast

Question: how closely do predicted units match recorded sales for a fictional SKU?

| Day | Actual sales | Forecast | Absolute error | Squared error |
| --- | ---: | ---: | ---: | ---: |
| 1 | 12 | 11 | 1 | 1 |
| 2 | 8 | 10 | 2 | 4 |
| 3 | 10 | 10 | 0 | 0 |
| 4 | 14 | 13 | 1 | 1 |
| **Total** | **44** | **44** | **4** | **6** |

- MAE = 4 / 4 = **1.00 unit/day**.
- RMSE = sqrt(6 / 4) = **1.225 units/day** (approximately 1.22).
- WAPE = 4 / 44 × 100% = **9.09%**.

Four days are insufficient for model selection. A proper evaluation uses time-ordered training and validation, a separate holdout, an appropriate benchmark and careful handling of closed or out-of-stock days. Forecasts of sales are not necessarily forecasts of unconstrained demand.

## 2. Illustrative replenishment threshold

| Assumption | Value |
| --- | ---: |
| Expected daily demand | 10 units |
| Supplier lead time | 3 days |
| Safety allowance | 10 units |
| Physical stock | 24 units |
| Confirmed incoming stock | 6 units |

Simplified reorder point = (10 × 3) + 10 = **40 units**. Inventory position in this simplified example = 24 + 6 = **30 units**.

Because 30 < 40, the product merits review. The 10-unit gap to the threshold is not automatically the purchase quantity: timing of incoming stock, stock available before receipt, order cycle, pack multiples, supplier minimums, freight, budget and uncertain demand matter. The real application's purchasing engine considers additional terms and does not use this example as a fixed rule.

## 3. Illustrative cashier shift (V9 scope)

A fictional cash drawer starts with Rp100,000. Cash sales total Rp85,000, non-cash sales Rp40,000, and a recorded full cash return is Rp10,000.

| Metric | Value (Rp) |
| --- | ---: |
| Opening float | 100,000 |
| Net cash sales | 75,000 |
| Expected physical cash | **175,000** |
| Counted physical cash | 174,000 |
| Reconciliation difference | **−1,000** |

Non-cash sales do not enter the drawer. The recorded return and actual refund have to be reconciled separately. This is a simplified per-register illustration, not total store cash flow or a bank balance. Partial returns are not advertised in the V9 stage.

## Interpretation

An operational dashboard becomes useful when the underlying sales, stock and cash records are comparable. Forecast accuracy, replenishment recommendations and checkout reconciliation answer different questions; none substitutes for stock counts or owner review.

[Return to StockPilot AI showcase](README.md)
