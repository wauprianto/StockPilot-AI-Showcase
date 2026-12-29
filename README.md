<div align="center">

# StockPilot AI
### Intelligent Inventory & Retail Operations

**Turn sales history into inventory decisions, purchasing plans and operational insight.**  
*Dari riwayat penjualan menuju keputusan stok, pembelian dan operasional yang terukur.*

[Case study](CASE_STUDY.md) · [Release scope](#release-scope) · [Developer portfolio](https://github.com/wauprianto)

**Documentation-only portfolio · Private application source · Limited staging**  
Portfolio snapshot: 29 December 2026

</div>

---

## Overview

StockPilot AI combines inventory accounting, point-of-sale records, demand forecasting and purchase planning for small retail operations. Predictra evaluates forecasting methods against sales history; the purchasing engine translates demand estimates, supplier terms, budget and stock conditions into reviewable recommendations.

The system supports decisions rather than automatically placing orders or transferring money. Records, forecasts and what-if scenarios are deliberately distinguished.

## Operational workflow

```mermaid
flowchart LR
  A[Sales and stock movements] --> B[Validate sales history]
  B --> C[Predictra demand forecast]
  C --> D[Stock risk and purchasing plan]
  E[Supplier price and lead time] --> D
  F[Budget and existing stock] --> D
  D --> G[Owner reviews draft purchase]
  G --> H[Receive and reconcile stock]
  H --> A
```

*Conceptual workflow, not a disclosure of internal infrastructure.*

## Capabilities

| Area | Product functionality |
| --- | --- |
| Inventory & warehouses | SKU catalogue, suppliers, locations, stock movements, purchasing, receipt tracking and operational history. |
| Point of sale | Cart, recorded payment method, sales receipts, cancellation and stock reconciliation. Payments and refunds occur outside the application. |
| Predictra forecasting | Seasonal naïve/average, exponential smoothing, Croston SBA and selected regression/tree models for eligible histories. Short histories fall back to a simpler estimate. |
| Model evaluation | Forward validation, held-out evaluation, MAE/RMSE, empirical error ranges, anomaly markers and feature-contribution analysis for selected models. |
| Purchasing optimization | Safety stock, reorder point, EOQ, per-SKU supplier offers, lead times, minimum order quantities, pack multiples and budget-constrained options. |
| Local Copilot | Bounded Indonesian-language questions mapped to local rules and computed forecasts; not an unrestricted generative model. |
| Operational intelligence | Later staging versions add inventory ABC, turnover when sufficient evidence exists, stock-age/expiry cues, FEFO, restock scenarios and CSV workflows. |
| Retail finance | Later staging versions record operating expenses, payable balances, estimated gross/operating profit and cash reconciliation. Price and break-even scenarios do not rewrite accounting records. |
| Team & cashier operations | V9 staging adds verified team invitation flows, optional cashier shifts, checkout quote checks, full returns and printable receipts. |

## Release scope

| Version | Status and scope |
| --- | --- |
| **V1–V3** | Main source includes core inventory/POS, Predictra V2 and purchasing optimization V3. |
| **V4–V6** | Development and limited private staging: multi-organization access, PWA, improved data quality, operational analytics, batch and stocktake flows. |
| **V7–V8** | Limited private staging: finance records, daily operational control center and read-only price simulations. |
| **Studio / V9** | Limited private staging: Liquid × Sapphire interface, responsive workflow updates, verified invitation claims, cashier shifts, checkout validation and full returns. |

The documented V9 staging release on 29 December was reported READY, with local and staged validation records. **Production remains NO-GO.** Hosted recovery, backup handover, physical-device/printer checks and sustained capacity validation remain release requirements. This portfolio does not advertise a public live app, production service or customer readiness.

## Analytical methods

- Compare candidate forecast methods on forward windows without using the final holdout for selection.
- Interpret forecast errors against a naïve or simple benchmark; unusual or missing observations require review.
- Use projected demand, uncertainty, lead time, open purchasing commitments and budget to compare replenishment options. Candidate sampling for larger catalogues may miss the best combination.
- Recorded sales may understate unconstrained demand when inventory is unavailable. Later staging versions distinguish stockout, closure and incomplete-day flags, with heuristic imputations; these are not measured lost sales.
- Keep purchase recommendations, manual adjustment, confirmed receipt and cash settlement as separate events.

## Worked case study

A fictional SKU's four-day forecast is compared with recorded sales:

| Metric | Example |
| --- | ---: |
| Actual sales | 44 units |
| Absolute forecast error | 4 units |
| MAE | 1.00 unit/day |
| RMSE | 1.22 units/day |
| WAPE | 9.09% |

A separate simplified planning scenario uses expected demand of 10 units/day, a three-day lead time and a 10-unit safety allowance. The illustrative reorder point is 40 units; effective inventory of 30 units triggers a review.

[See the calculations, limitations and cashier reconciliation example](CASE_STUDY.md).

## Technology & engineering

**JavaScript · Node.js · Python (model lab) · PostgreSQL / Supabase · Edge Functions · PWA · Vercel (private staging)**

- Role-aware application workflows and reviewable inventory mutations.
- Forecast diagnostics, reproducible synthetic test fixtures, data validation and transactional consistency.
- Documented automated checks include business logic, model and database tests, isolated account access and browser fixtures. Historical release checks were reviewed for this showcase; they were not rerun here.

## Access & privacy

This repository includes only public-facing documentation and original synthetic examples. It does not expose private staging links, source, customer records, supplier details, prices from real businesses, credentials or environment configuration. There is no advertised public live demo. The showcase is not an inventory guarantee, accounting ledger or payment processor.

---

## Bahasa Indonesia

StockPilot AI menggabungkan inventaris, kasir, pemasok, prediksi permintaan dan optimasi pembelian. Predictra memakai evaluasi model berbasis deret waktu; rekomendasi pembelian mempertimbangkan kebutuhan stok, pemasok, lead time dan anggaran.

V9 masih staging privat terbatas, mencakup pembaruan Studio, undangan anggota, shift kasir, validasi checkout dan retur penuh. Produksi belum siap dirilis. [Studi kasus](CASE_STUDY.md) memakai angka sintetis untuk mendemonstrasikan metode, bukan hasil usaha nyata.

---

**Portfolio by Prian** · [GitHub profile](https://github.com/wauprianto)  
© 2026 StockPilot AI. All rights reserved. No license to the private application is granted.
