# ABC Executive Summary & Profitability Dashboard

An interactive executive sales and profitability dashboard built in **Microsoft Excel** using **Pivot Tables**, **Pivot Charts**, **Bing Map Charts**, and **Slicers**, designed with a clean card-based layout inspired by modern BI tools like Power BI and Tableau[cite: 1].

![ABC Executive Summary & Profitability Dashboard](image/dashboard-preview.png)

---

## 📌 Key Highlights & KPIs

At a glance, the dashboard tracks revenue, profitability, cost structure, order volume, and regional performance[cite: 1]:

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Revenue** | **$644.9k** | Overall sales revenue across all filtered segments[cite: 1] |
| **Total Gross Profit** | **$296.3k** | Gross profit earned across orders[cite: 1] |
| **Total Profit Margin** | **45.94%** | Gross profit relative to total revenue[cite: 1] |
| **Total Unit Sold** | **6,695** | Total quantity of items sold[cite: 1] |
| **Total Orders** | **2,706** | Total order count[cite: 1] |
| **COGS** | **$348.7k** | Total Cost of Goods Sold[cite: 1] |

---

## 📊 Dashboard Visuals & Interactivity

* **Monthly Revenue & Profit:** Dual-line trend chart comparing **Total Revenue** and **Total Gross Profit** across months with data labels[cite: 1].
* **Top 5 Country by Revenue:** Horizontal bar chart highlighting leading European markets (including the United Kingdom, Germany, France, Italy, and Spain)[cite: 1].
* **Revenue Share by Channel:** Breakdown across **Online Store (40%)**, **Corporate (28%)**, **Retail Partners (18%)**, and **Marketplace (14%)**[cite: 1].
* **Region-wise Comparison:** Doughnut chart comparing performance across **Western Europe**, **Central Europe**, **Northern Europe**, and **Southern Europe**[cite: 1].
* **Country-wise Map Chart:** Geographic choropleth map powered by Excel's Bing Map chart to visualize revenue distribution across countries[cite: 1].
* **Dynamic Slicers:** Filter the dashboard dynamically by **Product Category** (*Camping, Cycling, Fitness, Hiking, Travel*), **Country**, and **Quarter** (*Q1–Q4*)[cite: 1].
* **Quick Navigation Buttons:** Top-bar buttons (`All Pivot Table` and `Sales Data`) for jumping between the visual layer, underlying Pivot Tables, and raw sales data[cite: 1].

---

## 🗂️ Repository Structure

```text
├── image/
│   └── dashboard-preview.png       # Dashboard screenshot
├── Excel Sales Dashboard.xlsx      # Excel workbook (Raw Data, Pivot Tables & Dashboard)
└── README.md                       # Project documentation
