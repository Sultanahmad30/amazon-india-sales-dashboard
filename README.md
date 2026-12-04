# Amazon India Sales Dashboard

**Student:** Md Sultan Ahmad  
**Tool Used:** Microsoft Excel

## 1. Project Overview
This project analyzes Amazon India sales data using Microsoft Excel. It presents key sales and profit KPIs, monthly trends, category-wise sales, and payment method analysis through an interactive dashboard.

## 2. Dataset
- Total Records: 10,000
- Date Range: January 2024 – August 2026
- Dataset: Amazon India Sales Data
- **Original dataset:** `data/Amazon_Sales_Data_India.xlsx` (kept unchanged).
- **Cleaned dataset:** `data/cleaned_data.xlsx` (prepared for analysis).

## 3. Data Preparation
- Reviewed missing values and duplicate Order IDs.
- Checked data types and sales calculations.
- Prepared a separate working dataset for analysis.
- Kept the original dataset unchanged.

## 4. KPI Definitions
- **Total Sales:** Sum of Total Sales.
- **Total Profit:** Sum of Profit.
- **Total Orders:** Count of Order IDs.
- **Units Sold:** Sum of Quantity.
- **Average Order Value:** Total Sales / Total Orders.
- **Profit Margin:** (Total Profit / Total Sales) × 100.

## 5. Dashboard Preview
![Amazon India Sales Dashboard](screenshots/dashboard.png)

## 6. Key Dashboard Metrics
- **Total Sales:** ₹15,57,89,893.89
- **Total Profit:** ₹3,31,67,008.49
- **Total Orders:** 10,000
- **Units Sold:** 24,926
- **Average Order Value:** ₹15,578.99
- **Profit Margin:** 21.29%

## 7. Dashboard Analysis
The dashboard includes monthly sales and profit trends, category-wise sales analysis, and payment method analysis. The interactive timeline and slicers allow users to explore the data by order date, category, and payment method.

## 8. How to Use the Dashboard
- Open `dashboard/Amazon_Sales_Dashboard.xlsx` in Microsoft Excel.
- Use the Order Date timeline to filter by month and year.
- Use the Category slicer to view category-wise sales.
- Use the Payment Method slicer to filter payment-wise sales.
- Observe how the KPI cards and charts respond to filters.

## 9. Limitations
The current dashboard focuses on monthly sales and profit trends, category-wise sales, and payment methods. Product-level, order-status, return/cancellation, fulfilment, and state-wise analysis are not included.

## 10. Project Files
- `dashboard/`: Interactive Excel dashboard.
- `data/Amazon_Sales_Data_India.xlsx`: Original dataset.
- `data/cleaned_data.xlsx`: Cleaned dataset used for analysis.
- `screenshots/`: Dashboard preview, chart images, and PDF export.
