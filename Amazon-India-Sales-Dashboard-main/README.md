# Amazon India Sales Dashboard

**Student:** Varad Dhumale 
**Project:** Amazon India Sales Dashboard  
**Tool Used:** Microsoft Excel

## 1. Project Overview

This project presents an Excel-based dashboard for analyzing Amazon India sales performance. It is designed to help a non-technical manager quickly understand business performance through KPI cards, charts, and summaries.

The dashboard covers sales and profit trends, product and category performance, order status, returns and cancellations, payment methods, fulfilment methods, and state-wise performance. Its purpose is to make business information easier to understand and support better decisions.

## 2. Dataset

The project uses the Amazon India sales dataset supplied for the internship project.

- **Dataset file:** `Amazon_Sales_Data_India.xlsx`
- **Analysis and dashboard tool:** Microsoft Excel
- **Dataset areas used:** Orders, sales, products/categories, order status, payment method, fulfilment method, and state/geographic information.

The original dataset is stored in the `data/` folder.

## 3. Data Preparation

The dataset was used to prepare summaries and visualizations for the dashboard. The analysis is organized around the business questions in the project brief:

- Overall sales and profit performance
- Category and product performance
- Order status, returns, and cancellations
- Payment, fulfilment, and geographic performance

The original dataset is retained separately in the repository.

## 4. KPI Definitions

The dashboard displays the following main KPIs:

- **Total Sales:** ₹16.68 Cr — total sales value displayed by the dashboard.
- **Total Profit:** ₹3.32 Cr — total profit displayed by the dashboard.
- **Total Orders:** 10,000 — total orders displayed by the dashboard.
- **Total Units Sold:** 24,828 — total units displayed by the dashboard.
- **Average Order Value (AOV):** ₹16,670 — average order value displayed by the dashboard.
- **Profit Margin:** 21.3% — profit margin displayed by the dashboard.
- **Returned Orders:** 486 — returned orders shown in the order-status section.
- **Cancelled Orders:** 600 — cancelled orders shown in the order-status section.
- **Return Rate:** 4.8% — return rate displayed by the dashboard.
- **Cancellation Rate:** 6.0% — cancellation rate displayed by the dashboard.

The values above are transcribed from the dashboard KPI cards. They should be interpreted according to the dashboard's filters and calculation logic.

## 5. Dashboard Sections

### Overall Sales & Profit Performance

This section summarizes the business using Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, and Profit Margin. It also includes a monthly sales and profit trend chart to help observe performance over time.

### Category & Product Performance

This section compares categories using sales, profit, and units sold, and includes a Top 10 Products by Sales chart. It helps identify categories and products that contribute strongly to business performance.

### Order Status & Revenue Loss

This section shows order-status distribution, including delivered, shipped, returned, and cancelled orders. It also presents return and cancellation rates and category-wise returns/cancellations.

### Payment, Fulfilment & Geographic Performance

This section compares sales and profit by payment method and fulfilment method. It also includes state-wise sales, state-wise profit, and state-wise orders.

## 6. Dashboard Preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

## 7. Key Findings

1. **Overall sales performance:** The dashboard reports total sales of **₹16.68 Cr** and total profit of **₹3.32 Cr**, with a displayed profit margin of **21.3%**.
2. **Order volume:** The dashboard reports **10,000 orders** and **24,828 units sold**.
3. **Average order value:** The displayed AOV is **₹16,670**, providing an overview of the average sales value per order.
4. **Order completion and losses:** The dashboard shows **8,147 delivered orders**, **888 shipped orders**, **486 returned orders**, and **600 cancelled orders**.
5. **Returns and cancellations:** The displayed return rate is **4.8%**, while the cancellation rate is **6.0%**. These are important areas to monitor because returns and cancellations affect successful order completion and sales performance.

## 8. Recommendations

1. **Monitor returns and cancellations:** Review the products and categories with higher returns or cancellations to identify possible product, listing, delivery, or customer-expectation issues.
2. **Focus on strong-performing products and categories:** Use the category and Top 10 Products charts to prioritize inventory, promotions, and marketing for products contributing strongly to sales.
3. **Review monthly and geographic performance:** Track the monthly sales/profit trend and state-wise charts regularly. Investigate markets or months with weaker performance and use the results to guide targeted business actions.

## 9. How to Use the Dashboard

The dashboard is designed to be read from top to bottom:

1. Review the KPI cards for an overall snapshot of sales, profit, orders, units, AOV, and profit margin.
2. Use the monthly trend chart to observe changes in sales and profit over time.
3. Review category and product charts to compare performance.
4. Check order status, returns, and cancellations.
5. Compare payment and fulfilment methods.
6. Review state-wise sales, profit, and order volume.

Use any available filters or slicers in the Excel dashboard to explore different data segments. KPI cards and charts should respond to the selections if they are connected to the dashboard's data model or PivotTables.

## 10. Limitations

- The analysis is limited to the records and fields available in the supplied dataset.
- Findings describe the dataset and dashboard view, not necessarily all Amazon India business activity.
- Dashboard figures may change when filters or slicers are applied.
- The dashboard provides descriptive analysis; it does not forecast future sales or establish the causes of sales, returns, or cancellations.

## Repository Contents

- `README.md` — Project overview, dashboard description, KPIs, findings, and recommendations.
- `data/` — Original dataset.
- `dashboard/` — Excel dashboard workbook.
- `screenshots/` — Dashboard screenshot and PDF export.
