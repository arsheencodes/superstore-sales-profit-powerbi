# Sales and Profit Analysis of Superstore Data Using Power BI

**Case Study — GITAM (Deemed to be University)**  
**Author:** Arsheen Khadeeja

---

## Overview

An end-to-end retail business intelligence case study analyzing a **21-column Superstore orders dataset** in **Microsoft Power BI** to uncover revenue drivers, discount-driven margin erosion, regional performance gaps, and customer segment trends.

### Headline KPIs
- **Total Sales:** `2.30M`
- **Total Profit:** `286.40K`
- **Overall Profit Margin:** `12.47%`

---

## Dashboard Preview

![Superstore Sales Analysis Dashboard](superstore_dashboard.png)

---

## Key Business Findings

1. **Category Performance:**
   - **Technology** leads in both sales (`0.84M`, ~36% share) and profit (`0.15M`).
   - **Office Supplies** generated `719,047.03` in sales and `122,490.80` in profit.
   - **Furniture** generated `741,999.80` in sales (`32.3%` share) but only `18,451.27` in profit.
2. **Discount-Driven Margin Erosion:** Sub-categories **Chairs** and **Tables** achieve high sales volume but yield low profitability due to heavy discounting.
3. **Regional Trends:** **East** and **West** regions show the strongest sales and profitability, whereas the **South** region lags in overall profit.
4. **Customer Segments:** **Consumer** contributes the largest share of sales, followed by **Corporate** and **Home Office**.
5. **Year-over-Year Growth (2016–2019):** Sales grew steadily from `0.48M` (2016) and `0.47M` (2017) to `0.61M` (2018) and `0.73M` (2019), while profit rose from `0.05M` to `0.09M`.

---

## Dashboard Visuals & Tools

- **KPI Cards:** Sum of Sales (`2.30M`), Sum of Profit (`286.40K`), Profit Margin (`12.47%`)
- **Interactive Slicers:** Region filter (`Central`, `East`, `South`, `West`)
- **Visualizations:** Clustered Column Chart (Sales, Quantity & Profit by Category), Treemap (Category & Sub-Category), Donut Chart (Segment Share), Pie Chart (Category Share), Filled/Bubble Map (Sales & Profit by State and Region), Line Chart (Yearly Sales & Profit Trends), and Summary Table
- **Tech Stack:** Microsoft Power BI Desktop, Power Query, DAX, Microsoft Excel

---

## Key Dataset Fields (21-Column Dataset)
- **Order & Shipping:** `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`
- **Customer & Geography:** `Customer ID`, `Customer Name`, `Segment`, `City`, `State`, `Postal Code`, `Region`, `Country`
- **Product:** `Product ID`, `Category`, `Sub-Category`, `Product Name`
- **Financials:** `Sales`, `Quantity`, `Discount`, `Profit`
