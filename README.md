# 📊 Excel Sales Analytics Dashboard

An interactive, end-to-end Excel dashboard built to analyse call centre performance data, track KPIs, and surface actionable business insights from raw transactional records.

---

## 📌 Project Overview

This project involves cleaning, transforming, and visualising over **1,500+ call centre records** spanning **2023–2024**. The dashboard enables business stakeholders to monitor representative performance, customer satisfaction, purchase trends, and call patterns — all within a single interactive Excel workbook.
---

<img width="1557" height="658" alt="image" src="https://github.com/user-attachments/assets/f8ab70f5-b8b8-4b2a-9628-a5d199045cd9" />


## 🗂️ Dataset Description

The raw dataset contains call centre interaction data with the following fields:

| Column | Description |
|---|---|
| Call Number | Unique ID for each call (e.g., Call_7271) |
| Customer ID | Unique customer identifier (C0001–C0015) |
| Duration (mins) | Length of the call in minutes |
| Representative | Sales rep who handled the call (R01–R05) |
| Date of Call | Date the call took place |
| Purchase Amount ($) | Value of purchase made during the call |
| Satisfaction Rating | Customer rating (0–5 scale) |
| FY | Financial year (2023 or 2024) |
| Day of Week | Day the call occurred |
| Duration Bucket | Categorised call length (Under 30 mins, Under 60 mins, 1–2 hours, More than 2 hours) |
| Customer Gender | Male / Female |
| Customer Age | Age of the customer |
| City | Customer's city (Cincinnati, Cleveland, Columbus) |

---

## 🔧 Tools & Techniques Used

- **Microsoft Excel** — Primary tool for all analysis and visualisation
- **PivotTables** — Summarising data by rep, city, month, day, and rating
- **VLOOKUP / Dynamic Formulas** — Pulling selected rep metrics into a summary table
- **Conditional Formatting** — Highlighting KPIs and performance thresholds
- **Data Validation** — Dropdown slicers for dynamic filtering
- **Charts** — Bar, column, and other chart types for visual storytelling
- **Calculated Fields** — Derived columns like Duration Bucket, Rating Rounded, Day of Week

---

## 📈 Key KPIs Tracked

| KPI | Value (Overall) |
|---|---|
| Total Calls | 1,000 |
| Total Purchase Amount | $96,623 |
| Total Call Duration | 89,850 mins |
| Average Satisfaction Rating | 3.89 / 5 |
| Calls with 5-Star Rating | 307 |

---

## 🔍 Dashboard Features

- **Representative Performance Filter** — Select any rep (R01–R05) to dynamically view their individual call count, total purchase amount, and rating distribution
- **Monthly Call Volume** — Break down call activity across all 12 months
- **Day-of-Week Analysis** — Identify which days see the highest call volumes (Tuesday peaks at 44 calls for R02)
- **City & Gender Breakdown** — Understand the customer demographic split across Cincinnati, Cleveland, and Columbus
- **Customer-Level Revenue** — Drill into how much each customer (C0001–C0015) contributed per representative
- **Rating Distribution** — View how satisfaction ratings are spread (1 through 5 stars) for any selected rep

---

## 📁 Project Structure
Excel-Sales-Analytics-Dashboard/

│

├── Excel-Sales-Analytics-Dashboard.xlsx   # Main workbook

│   ├── Data Sheet       # Raw call centre data (cleaned)

│   ├── PIVOT Sheet      # All PivotTables powering the dashboard

│   └── Call Centre Report Sheet   # Final interactive dashboard

│

└── README.md
---

## 💡 Insights Uncovered

- **R02** handled the most calls (218) and generated **$20,581** in purchase amount
- **Cleveland** had the highest number of customer interactions (389 calls), driven largely by female customers (326)
- **Tuesday** was consistently the busiest call day
- Calls rated **4 stars** were the most common outcome — suggesting generally positive but improvable service
- **C0005 (Columbus)** and **C0004 (Cincinnati)** were among the highest revenue-generating customers across all reps

---

## 🚀 How to Use

1. Download the `.xlsx` file
2. Open in Microsoft Excel (2016 or later recommended)
3. Navigate to the **Call Centre Report** sheet to access the interactive dashboard
4. Use the dropdown to select a **Representative** and all KPIs will update dynamically

---

## 👤 Author

**Siddhant Roy**
Data Analyst | Python • SQL • Excel • Tableau
[LinkedIn](https://www.linkedin.com/in/siddhant-roy-02548769200516516546/) • [GitHub](https://github.com/siddhantroy41)
