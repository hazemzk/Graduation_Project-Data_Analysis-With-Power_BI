# 🛒 Olist Brazilian E-Commerce — Power BI Sales & Logistics Dashboard

An end-to-end Business Intelligence capstone project analyzing **~100K+ e-commerce orders** from Brazil (2016–2018) using **Power BI**, **Power Query**, **Star Schema Data Modeling**, and **DAX**.

---

## 📌 Project Context
- **Academy:** Smart Investment Solution - SIS
- **Period:** 2025 – 2026
- **Author:** Hazem Marie Salheen ([LinkedIn](https://www.linkedin.com/in/hazemzk-mariy-salhin/))
- **Dataset Source:** [Olist Brazilian E-Commerce Public Dataset (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Post Link:** [linkedIn](https://lnkd.in/p/eJTBSdM5)

---

## 🎯 Business Objectives
- Track overall sales performance, order volume, and Average Order Value (AOV).
- Identify top-performing product categories and peak seasonal trends (e.g., Black Friday 2017).
- Monitor delivery efficiency (`On Time` vs. `Late` orders) and its impact on customer review scores.
- Map seller and customer distribution across Brazilian states and cities.

---

## 🛠️ Data Pipeline & Methodology

### 1. Data Cleaning (Power Query)
- Standardized Brazilian city names by removing diacritical marks (e.g., `abaeté` → `abaete`, `são paulo` → `sao paulo`) and trimming whitespace.
- Handled `(Blank)` and null values in date fields and categorical columns.
- Cleaned and prepared geographic coordinates (`geolocation_lat` / `geolocation_lng`) to prevent summarization errors and ensure accurate Brazil-focused mapping.

### 2. Data Modeling (Star Schema)
- Built a clean **Star Schema** centered around `olist_orders_dataset` as the main Fact table.
- Connected dimension tables (`Date Table`, `Customers`, `Products`, `Sellers`, `Order Payments`, `Order Reviews`, `Order Items`) using **Single-direction 1-to-Many relationships**.
- Resolved Many-to-Many relationship issues and isolated `AllMeasures` into a dedicated measures table.

### 3. DAX Calculations
Key measures and calculated columns created:
- `Total Orders` (`99,440`)
- `Total Items Sold` (`112,650`)
- `Total Sales / Payments` (`15.74M BRL`)
- `Canceled Orders` (`625`)
- `Avg Delivery Days` (`12.50 days`)
- `Average Order Value (AOV)` (`159.33 BRL`)
- `Delivery Status` (`On Time`, `Late`, `Not Delivered`) & `Avg Review Score`

---

## 📊 Dashboard Structure
1. **Home (Executive Overview):** Top KPIs, Monthly Sales Trend, Delivery Status Breakdown (`On Time` vs. `Late`), Orders by Review Score (1–5 Stars), and Top Product Categories.
2. **Map (Geospatial Analysis):** Interactive Brazil map showing seller concentration across states using Latitude & Longitude.
3. **Sellers (Customer & Seller Data):** Top Seller Cities, Sales by Customer State (`SP`, `RJ`, `MG`, etc.), and Category Sales vs. Customer Count scatter plot.
4. **Custom Tooltip:** Hidden hover page for quick contextual insights.

All pages feature a unified **Sidebar UI** with navigation buttons and interactive slicers (`Year`, `Order Status`, `Customer State`, `Payment Type`).

---

## 💡 Key Insights
- **São Paulo (SP)** dominates both seller concentration and total revenue across Brazil.
- **Health & Beauty**, **Watches & Gifts**, and **Bed, Bath & Table** are the highest-grossing product categories.
- **Credit Cards** account for the vast majority of payments (~78.9%).
- On-time deliveries drive strong customer satisfaction, with **5-star reviews** representing the largest share of feedback (~57K orders).

---

## 📂 Repository Contents
- `Olist_Sales_BI.pbix` — Full Power BI report
- `screenshots/` — Final dashboard images (`Home`, `Map`, `Sellers`)
- `README.md` — Project documentation
