# 🛒 Amazon E-Commerce Sales & Operations Analytics Dashboard (Power BI)

## 📌 Project Overview
An interactive executive Power BI dashboard analyzing **100,000+ Amazon-style e-commerce transactions** across 5 years (2020–2024). Designed using Amazon's official brand color palette (`#131921`, `#232F3E`, `#FF9900`, `#EAEDED`), this dashboard provides actionable insights into revenue growth, order fulfillment efficiency, payment preferences, and geographic performance.

![Amazon Sales Dashboard](Amazon_Sales_Dashboard.png)

---

## 📊 Key Performance Indicators (KPIs)
* **Total Revenue:** `$91.83M`
* **Total Orders:** `100K` (`100,000`)
* **Total Units Sold:** `300.14K` (`300,140`)
* **Average Order Value (AOV):** `$918.26`
* **Delivery Success Rate:** `74.63%`
* **Return & Cancellation Rate:** `6.08%`

---

## 🛠️ Tools & Techniques Used
* **Power Query Editor:** Data cleaning, schema validation, date-type standardization (`OrderDate`), and percentage formatting (`Discount`).
* **DAX (Data Analysis Expressions):** Engineered custom measures using `SUM`, `DISTINCTCOUNT`, `DIVIDE`, `CALCULATE`, and `IN` operators.
* **Data Visualization & UX:** Interactive cross-filtering, Top-N filtering (`Top 10 Cities`), global slicers (`Year`, `Category`, `Country`), and custom executive card layouts.

---

## 💡 Key Business Insights
1. **Payment Channel Dominance:** Credit Cards (`$32.10M`) and Debit Cards (`$18.54M`) account for over **55% of total revenue**, followed by UPI (`$13.90M`) and Amazon Pay (`$13.70M`).
2. **Category Consistency:** Revenue is evenly distributed across all six product categories, led by **Electronics (`$15.58M`)** and **Sports & Outdoors (`$15.36M`)**.
3. **Order Fulfillment Health:** Nearly **75% of all orders** are successfully delivered, while combined returns (`3.05%`) and cancellations (`3.03%`) remain controlled at **6.08%**.
4. **Top Performing Cities:** **Charlotte (`$4.75M`)**, **Dallas (`$4.73M`)**, and **San Jose (`$4.67M`)** lead regional revenue generation.
