# Evaluation Notes: Supply Chain Control Center (BI-INT-03)

Author: Seraz Ahamad | Batch: DABATCH24&25WKDY2026

These notes show how each requirement of the assignment brief is met, how the numbers were validated, and what to know before relying on the results.

## 1. Requirement checklist

### Data preparation
| Requirement | Status | Where |
|---|---|---|
| Correct data types (currency, whole number, decimal) | Done | `powerbi/power_query.m` |
| Custom column: Total End-to-End Lead Time = Manufacturing lead time + Shipping times | Done | `power_query.m` |
| Custom column: Stock Status Category (< 20 Critical Low, <= 50 Moderate, > 50 Healthy) | Done | `power_query.m` |

### DAX measures (`_Measures` table)
| Measure | Status | Expected value |
|---|---|---|
| Total Revenue | Done | 577,604.82 |
| Total Operational Cost | Done | 5,281.48 |
| Net Margin | Done | 99.09% |
| Avg Shipping Time | Done | 5.75 days |
| Avg Defect Rate | Done | 2.28 |
| On-Time Rate | Done | 43% |

### Dashboard pages
| Page | Visuals required | Status |
|---|---|---|
| 1 | Title, 3 slicers, 5 KPI cards, gauge (target 0.85), clustered column (revenue vs cost), donut (inspection) | Done |
| 2 | Clustered bar (carrier speed), line + column combo (mode), clustered column (routes x carriers), supplier table with defect > 2.5% in soft red | Done |
| 3 | Stock status donut, scatter (stock vs units sold), matrix with data bars and Critical Low in red | Done |

### Written report (PDF, 4-5 pages)
| Section | Status |
|---|---|
| 1. Title page | Done |
| 2. Business problem and scope | Done |
| 3. Feature engineering and DAX | Done |
| 4. Screenshots with 3-4 line walkthrough per page | Done (replace with real Power BI screenshots) |
| 5. At least 5 quantitative insights | Done (7) |
| 6. At least 3 recommendations | Done (4) |

## 2. Validation
Every number was recomputed in pandas (`analysis/verify_metrics.py`) and compared with the Power BI card values.

| Check | Power BI / report | Independent check |
|---|---|---|
| Rows | 100 SKUs | 100 |
| Revenue | $577.6K | 577,604.82 |
| Operational cost | $5.28K | 5,281.48 |
| On-time rate | 43% | 0.43 |
| Stock status split | 27 / 26 / 47 | 27 / 26 / 47 |
| High-demand low-stock SKUs | 7 | SKU4, 9, 36, 44, 47, 58, 78 |
| SKUs with defect > 2.5% | 45 | 45 |

## 3. Metric definitions
- **On-time:** a SKU with Shipping times <= 5 days (the SLA in the brief). Rate = on-time SKUs / all SKUs.
- **Operational cost:** sum of Shipping costs and Manufacturing costs.
- **Critical Low:** Stock levels < 20 (reorder trigger).
- **High-demand, low-stock:** Number of products sold >= 800 and Stock levels < 20.
- **Defect threshold:** 2.5%, applied to the average defect rate per supplier.

## 4. Assumptions and known limitations
- Net margin of 99.1% is a dataset artifact (cost columns are small unit values), not a real profit margin.
- 100 SKUs and no dates: no trend, forecast or seasonality analysis is possible.
- On-time rate is measured per SKU, not per order, and averages are unweighted.
- The Road-faster-than-Air result is an observation, not a proven cause. Route and carrier mix should be checked.
- Currency symbol is assumed; the source does not state one.

## 4b. Troubleshooting notes (issues met during the build)
- **Conditional formatting colored every row:** the format style was Gradient. Switch to **Rules**.
- **Rule matched nothing:** the threshold must match the measure's scale. Use 2.5 if the value is 2.67-style, or 0.025 if the measure is a Percentage.
- **Manufacturing lead time showed 1477:** the field was summarized as Sum; change it to Average (14.77).
- **Avg Shipping Time drawn as bars:** the field was in Column y-axis. Move it to Line y-axis on the Line and clustered column chart.

## 5. Before publishing (author checklist)
- [ ] Replace `images/dashboard_page1-3.png` with real screenshots from the .pbix
- [ ] Add `powerbi/Seraz_Ahamad_Supply_Chain_Dashboard.pbix` to the repo
- [ ] Confirm the numbers on the dashboard match the table in section 2
- [ ] Check all README images and links render on GitHub

## 6. Possible extensions
- Weight defect rate by production volume.
- Add a date field to show trends in shipping time and stock.
- Cost-per-unit comparison by mode.
- Reorder-point calculation using sales velocity x lead time.
