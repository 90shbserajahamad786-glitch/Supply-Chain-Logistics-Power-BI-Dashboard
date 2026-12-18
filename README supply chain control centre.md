# Supply Chain, Logistics & Fulfillment Control Center

**A 3-page Power BI dashboard and capstone report that pinpoints carrier delays, high-defect suppliers and warehouse stock-out risk.**

`Power BI` `Power Query (M)` `DAX` `Python (pandas, matplotlib)` `Data Visualization` `Supply Chain Analytics`

> Capstone Assignment 3 (BI-INT-03), IIM Skills Applied Data Science & Business Intelligence Internship
> Author: **Seraz Ahamad** | Batch: DABATCH24&25WKDY2026

---

## Table of Contents
1. [Business problem](#1-business-problem)
2. [Headline results](#2-headline-results)
3. [Dataset](#3-dataset)
4. [Tools & skills](#4-tools--skills)
5. [Repository structure](#5-repository-structure)
6. [Approach](#6-approach)
7. [Dashboard walkthrough](#7-dashboard-walkthrough)
8. [Key insights](#8-key-insights)
9. [Recommendations](#9-recommendations)
10. [Assumptions & limitations](#10-assumptions--limitations)
11. [How to reproduce](#11-how-to-reproduce)
12. [Contact](#12-contact)

---

## 1. Business problem
Late shipments, unreliable carriers, defective output and empty shelves reduce customer retention and operating margin. These problems sit in different places (suppliers, carriers, warehouses) and are usually reviewed separately, so managers see them only after a customer is affected.

This project joins supplier, manufacturing, carrier, route and inventory data into **one control center** that answers three questions:

| Question | Dashboard page |
|---|---|
| Which carriers, modes and routes cause delivery delays against the 5-day SLA? | Page 2 |
| Which suppliers produce too many defects (> 2.5%)? | Page 2 |
| Which SKUs are about to stock out (< 20 units), and are they high-demand? | Page 3 |

## 2. Headline results

| Metric | Value |
|---|---|
| Total revenue | **$577.6K** |
| Total operational cost (shipping + manufacturing) | **$5.28K** |
| On-time fulfillment rate (shipping <= 5 days) | **43%** vs **85%** target |
| Average shipping time | **5.75 days** |
| Average end-to-end lead time | **20.5 days** |
| Average defect rate | **2.28%** |
| SKUs in Critical Low stock (< 20 units) | **27 of 100** (hold **$172.9K**, 29.9% of revenue) |

## 3. Dataset
- **Source:** [Supply Chain Data Analysis, Kaggle (litonislam)](https://www.kaggle.com/datasets/litonislam/supply-chain-data-analysis), a file of **100 SKUs x 24 columns**, no null values.
- **File in this repo:** `data/supply_chain_data.csv`
- **Dimensions:** 3 product types (skincare, haircare, cosmetics), 5 suppliers, 5 locations (Mumbai, Kolkata, Delhi, Bangalore, Chennai), 3 carriers (A, B, C), 4 transportation modes (Air, Rail, Road, Sea), 3 routes (A, B, C).
- **Key columns:** Product type, SKU, Price, Availability, Number of products sold, Revenue generated, Stock levels, Lead times, Order quantities, Shipping times, Shipping carriers, Shipping costs, Supplier name, Location, Production volumes, Manufacturing lead time, Manufacturing costs, Inspection results, Defect rates, Transportation modes, Routes.
- **Note:** the file has both `Lead times` and `Lead time`. The analysis uses `Lead times` (inventory matrix) and `Manufacturing lead time` (end-to-end lead time).

## 4. Tools & skills
- **Power BI Desktop:** data model, 3-page interactive report, slicers, gauge, combo chart, scatter, matrix, conditional formatting (rules and data bars)
- **Power Query (M):** data typing, custom columns (feature engineering)
- **DAX:** KPI measures in a dedicated `_Measures` table
- **Python (pandas, matplotlib):** independent verification of every dashboard number and the charts in this README

## 5. Repository structure
```
.
├── README.md
├── EVALUATION_NOTES.md           # requirement checklist, validation, assumptions
├── data/
│   └── supply_chain_data.csv
├── powerbi/
│   ├── Seraz_Ahamad_Supply_Chain_Dashboard.pbix
│   ├── power_query.m             # data types + 2 custom columns
│   └── measures.dax              # all DAX measures
├── report/
│   └── Seraz_Ahamad_Supply_Chain_Report.pdf   # 5-page capstone report
├── analysis/
│   ├── verify_metrics.py         # re-computes every KPI with pandas
│   └── make_charts.py            # generates the charts in /images
└── images/                       # dashboard screenshots + insight charts
```

## 6. Approach

### 6.1 Data preparation (Power Query)
- Enforced data types: Price, Revenue generated, Shipping costs and Manufacturing costs as currency; Stock levels, Lead times, Order quantities, Shipping times and Production volumes as whole numbers; Defect rates as decimal.
- Checked for nulls and duplicate SKUs: none found.

### 6.2 Feature engineering (two custom columns)

| Column | Logic | Purpose |
|---|---|---|
| **Total End-to-End Lead Time (Days)** | `Manufacturing lead time + Shipping times` | Full time from production to delivery. Average 20.5 days (max 38). |
| **Stock Status Category** | `Critical Low` if Stock < 20; `Moderate` if <= 50; else `Healthy` | Reorder-risk grouping. Result: 27 Critical Low, 26 Moderate, 47 Healthy. |

Full code: [`powerbi/power_query.m`](powerbi/power_query.m)

### 6.3 DAX measures
```DAX
Total Revenue          = SUM('Supply Chain'[Revenue generated])
Total Operational Cost = SUM('Supply Chain'[Shipping costs]) + SUM('Supply Chain'[Manufacturing costs])
Net Margin             = DIVIDE([Total Revenue] - [Total Operational Cost], [Total Revenue], 0)
Avg Shipping Time      = AVERAGE('Supply Chain'[Shipping times])
Avg Defect Rate        = AVERAGE('Supply Chain'[Defect rates])
On-Time Rate           = DIVIDE(CALCULATE(COUNT('Supply Chain'[SKU]), 'Supply Chain'[Shipping times] <= 5), COUNT('Supply Chain'[SKU]), 0)
```
**On-Time Rate** counts SKUs shipped within the 5-day SLA over all SKUs. It feeds the gauge (target 0.85). All measures respond to the three slicers (Product Type, Location, Transportation Mode).

Full list: [`powerbi/measures.dax`](powerbi/measures.dax)

## 7. Dashboard walkthrough

<!-- Replace images/dashboard_page1-3.png with your own Power BI screenshots (same file names). -->

### Page 1: Operations Summary
![Page 1](images/dashboard_page1.png)
- Header with three slicers (Product Type, Location, Transportation Mode) and five KPI cards.
- **Gauge:** on-time rate 43% against the 85% SLA target, 42 points short.
- **Clustered column:** revenue vs operational cost by product type. Skincare leads revenue ($241.6K, 41.8%).
- **Donut:** inspection results. Only 23% of SKUs passed, 36% failed, 41% are pending.

### Page 2: Shipping, Carrier & Route Performance
![Page 2](images/dashboard_page2.png)
- **Carrier bar chart:** Carrier B is fastest (5.30 days); A (6.14) and C (6.03) are slowest.
- **Combo chart:** total shipping cost (columns) and average shipping time (line) by mode.
- **Route chart:** order quantities by carrier. Route B carries the most volume (2,066 units).
- **Supplier table:** average defect rate above 2.5% is highlighted soft red. Supplier 5 is the only one above the line.

### Page 3: Inventory & Warehouse Health
![Page 3](images/dashboard_page3.png)
- **Stock status donut:** 27 Critical Low, 26 Moderate, 47 Healthy.
- **Scatter:** units sold vs stock levels per SKU, with a reorder line at 20 units and a high-demand line at 800 units. The bottom-right zone holds high-demand, low-stock SKUs.
- **Risk matrix:** Product type > SKU with stock, order quantity, lead time and revenue. Data bars on stock, Critical Low items in red.

## 8. Key insights

### 8.1 Delivery SLA is far below target
Only **43 of 100 SKUs** ship within 5 days, against the 85% target. 57 SKUs breach the SLA.

![SLA gap](images/01_sla_gap.png)

### 8.2 Road is the fastest mode, not Air
Road averages **4.72 days** (62% on time), Air 5.12 (54%), Rail 6.57 (25%), Sea 7.12 (24%). Air costs **$6.02** per shipment, about 21% more than Sea ($4.97) and 9% more than Road ($5.54), while not being faster than Road.

![Cost vs time](images/02_mode_cost_vs_time.png)

### 8.3 Carrier B beats A and C at the same price
Carrier B: 5.30 days, 51% on time. Carrier A: 6.14 days (39%). Carrier C: 6.03 days (34%). Cost per shipment is almost identical ($5.51 / $5.55 / $5.60), so slower carriers give no cost saving.

### 8.4 Defect risk concentrates in Supplier 5 and haircare
Supplier 5 has the highest defect rate (**2.67%**) and the longest manufacturing lead time (16.3 days). Supplier 1 is the benchmark (1.80%, 12.6 days). **45 of 100 SKUs** exceed 2.5% defects. Haircare averages 2.48% vs 1.92% for cosmetics. SKUs that failed inspection average 2.57% defects vs 2.04% for passed ones.

![Suppliers](images/03_supplier_defects.png)

### 8.5 A quarter of the portfolio is near stock-out
**27 SKUs** are below 20 units and carry **$172.9K (29.9%)** of revenue (skincare 13, haircare 9, cosmetics 5). Seven SKUs that sold 871-980 units each hold only 4-18 units (SKU4, 9, 36, 44, 47, 58, 78), and SKU68 has zero stock.

### 8.6 Stock is not aligned to demand
The correlation between stock levels and units sold is **0.02**. Replenishment is not driven by sales velocity.

![Stock risk](images/04_stock_risk.png)

### 8.7 Quality decisions are missing
Only 23 SKUs passed inspection, 36 failed and **41 are still pending**, so 41% of output has no quality decision.

![Revenue and quality](images/05_revenue_quality.png)

## 9. Recommendations
1. **Shift SLA-critical SKUs to Road and Carrier B.** Road: 4.7 days, 62% on time, cheaper than Air. Use Air only where Road is not available. Track on-time rate monthly against 85%.
2. **Put Supplier 5 on a corrective plan and move volume toward Supplier 1.** Target a 2.5% defect ceiling with penalty terms. Clear the 41 pending inspections so no batch ships without a pass/fail decision.
3. **Automate reorders below 20 units**, starting with the seven high-demand SKUs and SKU68. Set reorder points from sales velocity and lead time, since stock currently shows no link to demand.
4. **Add 5-day SLA terms with service credits** to Carrier A and C contracts (about 0.7-0.8 days slower than Carrier B at the same cost).

## 10. Assumptions & limitations
- **SLA definition:** 5 days (from the assignment brief) at SKU level, not order level.
- **Net margin of 99.1%** is a property of the dataset: shipping and manufacturing costs are tiny unit-scale values next to revenue. Treat it as an indicative ratio, not a true profit margin.
- **Currency** is not stated in the source; `$` is used for display.
- **Data size:** 100 SKUs and no time dimension, so no trends or seasonality can be shown.
- **Averages are unweighted.** Defect rate could be weighted by production volume for a more accurate supplier ranking.
- **Correlation is not causation.** The Road vs Air result should be checked by route and carrier mix before acting on it.
- The 800-unit "high demand" threshold on the scatter is an analyst choice based on the data distribution.

## 11. How to reproduce
1. Clone the repo and open `powerbi/Seraz_Ahamad_Supply_Chain_Dashboard.pbix` in Power BI Desktop (update the CSV path via Transform data > Data source settings if asked).
2. To rebuild from scratch: load `data/supply_chain_data.csv`, paste `powerbi/power_query.m` into the Advanced Editor, then create the measures from `powerbi/measures.dax`.
3. Verify the numbers independently:
   ```bash
   pip install pandas matplotlib
   python analysis/verify_metrics.py
   python analysis/make_charts.py     # regenerates /images/01-05
   ```

## 12. Contact
**Seraz Ahamad**
LinkedIn: [linkedin.com/in/seraz-ahamad-244718163](https://www.linkedin.com/in/seraz-ahamad-244718163) | GitHub: [github.com/90shbserajahamad786-glitch](https://github.com/90shbserajahamad786-glitch)
