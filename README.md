# 💊 Pharmaceutical Sales Performance & Customer Analytics

## 📌 Project Overview
An interactive, executive-level **Power BI Dashboard** analyzing global pharmaceutical sales performance (**$2.70 Billion** total revenue), distributor distribution channels, and sales team productivity across key product classes (*Antiseptics, Analgesics, Antibiotics, etc.*).

---

## 📊 Interactive Dashboard Previews

### 1. Executive Summary Page
![Executive Summary](executive_summary.png)
* **Total Sales:** $2.70 Billion revenue tracked across global regions.
* **Top Product Class:** Antiseptics ($548.01 Million).
* **Top Product:** Magnemunex ($362.33 Million).
* **Distribution Channels:** In-depth analysis comparing Hospital vs. Pharmacy channel breakdown.

### 2. Distributor & Customer Analysis
![Distributor Analysis](distributor_analysis.png)
* **Top Distributor:** Gerlach LLC ($3.50B across Germany & Poland).
* **Channel Distribution:** Retail (52.7%), Government (28.3%), Institution (25.9%), and Private channels.
* Regional mapping across European markets (Germany, Poland, UK, etc.).

### 3. Sales Team Performance
![Sales Team Performance](sales_team.png)
* **Sales Team Tracking:** Performance metrics across teams (Delta, Charlie, Bravo, Alfa).
* **Top Performers:** Individual performance tracking for Sales Managers (Britanny Bold) & Representatives (Jimmy Grey).
* Multi-year historical trend analysis (2017–2020).

---

## 🛠️ Data Architecture & Tech Stack
* **Analytics Tool:** Microsoft Power BI Desktop
* **Data Modeling:** Star Schema architecture connecting Fact Table (`FACT-sales`) with Dimension Tables (`DIM-channel`, `DIM-city`, `DIM-customer`, `DIM-distributor`, `DIM-product`, `DIM-sales-team`).
* **DAX Measures:** Custom DAX formulas created for year-over-year revenue, channel contributions, and regional rankings.
* **Visualizations:** KPI cards, stacked column charts, donut charts, geo-spatial bubble maps, and interactive matrix tables.

---

## 💡 Key Business Insights
1. **Flagship Revenue Driver:** Antiseptics account for the highest sales share ($548.01M), led by **Magnemunex**.
2. **Key Channel Dominance:** Retail pharmacies generate over 52% of total sales volume, indicating primary reliance on direct retail distribution.
3. **Core Geographic Market:** Germany and Poland represent the primary revenue hubs, driven heavily by the **Gerlach LLC** network.

---

## 🚀 How to Run / View
1. **Live Dashboard:** Click the live link in the GitHub 'About' section (hosted on NovyPro/Power BI Service).
2. **Power BI Desktop:** Download `pharma-analysis.pbix` and open directly in Power BI Desktop.
