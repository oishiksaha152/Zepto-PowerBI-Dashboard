# ⚡ Zepto Quick Commerce Analytics Dashboard
### Microsoft Elevate AICTE Internship — Power BI Project
**by Oishik Saha | Meghnad Saha Institute of Technology | MCA**

---

## 📖 The Story Behind This Project

Imagine you're a category manager at Zepto — one of India's fastest-growing quick-commerce platforms. Every day, thousands of orders are placed across 14 product categories. You have data — lots of it — but it's sitting in a raw CSV file with over 3,700 rows, prices in paisa instead of rupees, boolean flags instead of numbers, and no way to quickly answer the questions that matter most:

- *Which category is driving the most revenue right now?*
- *Which products are out of stock and costing us sales?*
- *Are our discounts actually helping or hurting margins?*

This project was born out of that exact problem. The goal was simple — **turn messy raw data into a clean, interactive, decision-making tool** that any manager could open and understand in seconds, without needing to be a data scientist.

---

## ❓ Why Was This Project Done?

Quick-commerce companies like Zepto generate massive volumes of transactional data daily. Without proper visualization, this data is useless. Traditional methods like Excel pivot tables are slow, static, and hard to share. Business managers need **real-time, interactive dashboards** that:

- Identify sales trends instantly
- Flag inventory problems before they become revenue losses
- Compare pricing strategies across categories
- Enable drill-down from high-level KPIs to individual product details

This project solves all of that using **Microsoft Power BI** — the industry-leading business intelligence tool.

---

## 🗂️ The Dataset

| Property | Details |
|---|---|
| **Source** | `zepto_v2.csv` — provided by AICTE Microsoft Elevate Internship |
| **Raw Records** | 3,732 rows |
| **Clean Records** | 3,731 products (after removing invalid rows) |
| **Columns** | Category, Name, MRP, Discount%, Available Quantity, Discounted Selling Price, Weight in Grams, Out of Stock, Quantity |
| **Categories** | 14 (Cooking Essentials, Munchies, Personal Care, Beverages, Biscuits, Dairy, Fruits & Vegetables, and more) |

---

## 🧹 Phase 1: Data Cleaning

Before building anything, the raw data needed serious cleaning. Here's what was wrong and how it was fixed:

### Problem 1 — Prices in Paisa
All MRP and Selling Price values were stored in paisa (e.g., 2500 instead of ₹25). This would make every chart wildly incorrect.

**Fix (Power Query):**
```
= Table.TransformColumns(Source, {
    {"mrp", each _ / 100, type number},
    {"discountedSellingPrice", each _ / 100, type number}
})
```

### Problem 2 — Boolean Out-of-Stock Flag
The `outOfStock` column had TRUE/FALSE text values, making it impossible to calculate OOS rates mathematically.

**Fix:** Converted to 1/0 numeric using Power Query conditional column.

### Problem 3 — No Revenue Column
There was no ready-made revenue field to aggregate.

**Fix (DAX):**
```
Total Revenue = SUMX(zepto_cleaned,
    zepto_cleaned[discountedSellingPrice_inr] *
    MAX(zepto_cleaned[availableQuantity], 1))
```

### Problem 4 — No Price Categorization
Products had no grouping by price range, making pricing analysis impossible.

**Fix:** Created `price_bracket` column:
- Under ₹100
- ₹100–500
- ₹500–1000
- Above ₹1000

---

## 📊 Phase 2: The Three Dashboards

### Dashboard 1 — Executive Sales & Revenue Overview
> *"Give me the big picture in 10 seconds"*

| Visual | Purpose |
|---|---|
| 4 KPI Cards | Total Revenue (₹22.82L), Avg Discount (7.62%), Total Products (4K), OOS Rate (12.1%) |
| Horizontal Bar Chart | Top 10 Products by Revenue |
| Scatter Plot | Discount % vs Sales Volume relationship |
| Donut Chart | Revenue split by Category |
| Matrix Table | Full category performance summary |
| Slicers | Price Bracket, Stock Status, Category |

---

### Dashboard 2 — Inventory & Demand Management
> *"Tell me what's running out before it's too late"*

| Visual | Purpose |
|---|---|
| 4 KPI Cards | OOS Rate (12.1%), In Stock Count (3K), OOS Count (453), Avg Available Qty (4.56) |
| Gauge Chart | Stock Status (0–30% range, target at 10%) |
| Histogram | Available Quantity Distribution for in-stock products |
| Horizontal Bar Chart | OOS Rate by Category (Biscuits highest at ~28%) |
| Stacked Bar Chart | In Stock vs OOS count per category |

---

### Dashboard 3 — Product Strategy & Pricing Analysis
> *"Help me price smarter and sell more"*

| Visual | Purpose |
|---|---|
| 4 KPI Cards | Avg Price Gap (₹14.88), Avg Profit Margin (9.49%), Heavy Discounters (6.24%), Highest MRP (₹2.60K) |
| Treemap | Product count by Price Bracket |
| Clustered Bar Chart | Average MRP vs Average Selling Price by Category |
| Scatter Plot | MRP vs Discount % by Category |
| Matrix Table | Full performance matrix with Total Products, Avg MRP, Avg Discount, OOS Rate, Revenue, Profit Margin |

---

## ⚙️ Phase 3: Interactivity

The dashboards aren't just pretty pictures — they're fully interactive:

- **Synced Slicers** — Category and Stock Status slicers sync across all 3 pages simultaneously
- **Cross-filtering** — Clicking any chart element filters all other visuals on the page
- **Navigation Buttons** — Three buttons at the bottom of each page let you jump between dashboards instantly
- **Drill-down** — Click a category in Dashboard 1 to see its detailed breakdown

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Main dashboard building tool |
| **Power Query (M Language)** | Data cleaning and transformation |
| **DAX (Data Analysis Expressions)** | Calculated measures and KPIs |
| **Python (pandas, matplotlib)** | Initial data exploration and cleaning |
| **CSV (zepto_v2.csv)** | Source dataset |

---

## 📐 DAX Measures Created

```dax
-- Total Revenue
Total Revenue = SUMX(zepto_cleaned,
    zepto_cleaned[discountedSellingPrice_inr] * MAX(zepto_cleaned[availableQuantity], 1))

-- OOS Rate
OOS Rate % = DIVIDE(
    COUNTROWS(FILTER(zepto_cleaned, zepto_cleaned[outOfStock_numeric] = 1)),
    COUNTROWS(zepto_cleaned)) * 100

-- Avg Price Gap
Avg Price Gap = AVERAGE(zepto_cleaned[mrp_inr]) - AVERAGE(zepto_cleaned[discountedSellingPrice_inr])

-- Avg Profit Margin
Avg Profit Margin % = DIVIDE(
    AVERAGE(zepto_cleaned[mrp_inr]) - AVERAGE(zepto_cleaned[discountedSellingPrice_inr]),
    AVERAGE(zepto_cleaned[mrp_inr])) * 100

-- Heavy Discounters
Heavy Discounters % = DIVIDE(
    COUNTROWS(FILTER(zepto_cleaned, zepto_cleaned[discountPercent] > 20)),
    COUNTROWS(zepto_cleaned)) * 100
```

---

## 🎨 Design Theme

The dashboard uses Zepto's brand identity:

| Element | Color |
|---|---|
| Page Background | `#1a0533` (Dark Purple) |
| Card Background | `#2d1050` (Medium Purple) |
| KPI Values | Coral Red |
| Charts | Purple / Teal tones |
| Matrix Headers | Purple `#9B5DE5` |
| Text | White `#FFFFFF` |

---

## 📁 Project Files

```
Zepto-PowerBI-Dashboard/
│
├── Zepto_Sales_Dashboard.pbix     ← Power BI Dashboard File
├── Zepto_Sales_Dashboard.pptx     ← Project Presentation (PPT)
├── zepto_cleaned.csv              ← Cleaned Dataset (3,731 rows)
└── README.md                      ← This file
```

---

## 💡 Key Insights Discovered

1. **₹22.82L total revenue** across 3,731 products in 14 categories
2. **Biscuits** category has the highest Out-of-Stock rate — urgent restocking needed
3. **Cooking Essentials and Munchies** are the top revenue-driving categories
4. **12.1% OOS rate** means roughly 1 in 8 products is unavailable to customers
5. **Average price gap of ₹14.88** between MRP and actual selling price
6. **Majority of products** are priced under ₹500 — value-driven portfolio

---

## 🚀 Future Scope

- Real-time data streaming via Power BI DirectQuery
- Predictive demand forecasting using Azure Machine Learning
- Geographic heatmaps for hyperlocal delivery demand
- Automated alerts when OOS rate crosses 20%
- Mobile-optimized dashboard layout
- Microsoft Teams integration for collaborative reporting

---

## 👤 Author

**Oishik Saha**
Master of Computer Applications (MCA)
Meghnad Saha Institute of Technology
📧 oishiksaha142@gmail.com

*Submitted as part of Microsoft Elevate AICTE Internship — February 2026*

---

## 📚 References

- [Microsoft Power BI Documentation](https://docs.microsoft.com/power-bi)
- [DAX Reference Guide](https://dax.guide)
- [Power Query M Language Reference](https://docs.microsoft.com/powerquery-m)
- [Python pandas Documentation](https://pandas.pydata.org)
- AICTE Microsoft Elevate Internship Guidelines — Feb 2026
