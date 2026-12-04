# Supply Chain, Logistics & Fulfillment Control Centre

An interactive **Power BI dashboard** that monitors supply chain performance for a beauty and personal-care product range (haircare, skincare, cosmetics). It tracks revenue, operational cost, on-time delivery against an SLA target, shipping performance, supplier quality and stock risk.

---

## Project Files

| File | Description |
|------|-------------|
| `Supply_Chain__Logistics___Fulfillment_Control_Centre.pbix` | Power BI report (3 pages) |
| `supplyChain.csv` | Source dataset (100 rows × 24 columns) |
| `README.md` | Project documentation |

---

## Dataset Overview

- **Records:** 100 SKUs (`SKU0` to `SKU99`), one row per SKU
- **Columns:** 24
- **Missing values:** none

| Category | Columns |
|----------|---------|
| Product | Product type, SKU, Price |
| Sales and demand | Number of products sold, Revenue generated, Customer demographics |
| Inventory | Availability, Stock levels, Order quantities |
| Shipping | Shipping times, Shipping carriers, Shipping costs, Transportation modes, Routes |
| Supplier and production | Supplier name, Location, Lead times, Lead time, Production volumes, Manufacturing lead time, Manufacturing costs |
| Quality | Inspection results, Defect rates |
| Cost | Costs |

### Categories in the data

- **Product type (3):** haircare (34), skincare (40), cosmetics (26)
- **Location (5):** Mumbai, Kolkata, Delhi, Bangalore, Chennai
- **Transportation modes (4):** Road, Rail, Air, Sea
- **Shipping carriers (3):** Carrier A, Carrier B, Carrier C
- **Routes (3):** Route A, Route B, Route C
- **Suppliers (5):** Supplier 1 to Supplier 5
- **Inspection results (3):** Pass (23), Fail (36), Pending (41)
- **Customer demographics (4):** Male, Female, Non-binary, Unknown

### Data notes

- The CSV has two similar columns, `Lead times` and `Lead time`. They are separate fields with different values.
- The dataset appears to be sample or synthetic data, so the results are for demonstration and portfolio purposes.

---

## Dashboard Pages

### 1. Supply Chain Operations Summary
- **Slicers:** Product Type, Location, Transportation Mode
- **KPI cards:** Total Revenue, Total Operational Cost, On-Time Rate, Avg Shipping Time (Days), Avg Defect Rate (%)
- **Gauge:** On-Time Rate (shipping ≤ 5 days) against the SLA target
- **Column chart:** Revenue vs. operational cost by product type
- **Donut chart:** Inspection results across SKUs

### 2. Shipping Carrier & Route Performance
- **Bar chart:** Average shipping time by carrier
- **Combo chart:** Average shipping time and shipping costs by transportation mode
- **Column chart:** Order quantities by route and carrier
- **Table:** Supplier quality, with defect rate, manufacturing lead time and production volume by location and supplier

### 3. Inventory and Stock Risk
- **Donut chart:** SKUs by carrier and stock status category
- **Matrix:** Lead times, order quantities, stock levels and revenue by product type and SKU
- **Scatter chart:** Products sold vs. stock levels, with a High Demand / Low Stock flag

---

## Key Metrics

| Metric | Definition |
|--------|------------|
| Total Revenue | Sum of `Revenue generated` |
| Total Operational Cost | Measure defined in the Power BI model |
| On-Time Rate | Share of SKUs with shipping time ≤ 5 days |
| Avg Shipping Time (Days) | Average of `Shipping times` |
| Avg Defect Rate (%) | Average of `Defect rates` |
| SLA Target | 85% on-time benchmark (shown on the gauge) |

### Headline figures from the source data

- Total revenue: about **577,605**
- Average shipping time: **5.75 days**
- Average defect rate: **2.28%**
- On-time rate (≤ 5 days): **43%**, well below the 85% SLA target
- Inspection results: 23 Pass, 36 Fail, 41 Pending

> Figures were calculated directly from `supplyChain.csv`. Values in the dashboard may change when slicers are applied.

---

## Tools Used

- **Power BI Desktop**: data modelling, DAX measures, visualisation
- **CSV**: source data

---

## How to Use

1. Download or clone this repository.
2. Open `Supply_Chain__Logistics___Fulfillment_Control_Centre.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path to point to `supplyChain.csv` (Home → Transform data → Data source settings).
4. Use the slicers (Product Type, Location, Transportation Mode) to explore the report.

---

## Key Insights

- On-time delivery is far below the 85% SLA target, so shipping speed is the main area to improve.
- Only 23 of 100 SKUs passed inspection, while 36 failed and 41 are still pending.
- The stock-risk page flags products with high demand but low stock levels.

---

## Author

**Seraz**
Aspiring Data Analyst | Power BI · SQL · Python
