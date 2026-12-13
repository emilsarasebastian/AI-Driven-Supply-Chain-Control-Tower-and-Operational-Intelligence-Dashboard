# AI-Driven Supply Chain Control Tower & Operational Intelligence Dashboard

### Tableau | Supply Chain Analytics | Inventory Intelligence | Logistics Optimization

---

## Project Overview

The **AI-Driven Supply Chain Control Tower & Operational Intelligence Dashboard** is an interactive Tableau analytics project designed to monitor, analyze, and improve key supply chain operations.

This project transforms operational data into meaningful business insights covering order fulfillment, inventory management, warehouse performance, transportation costs, supplier evaluation, and delivery efficiency.

It also includes an interactive What-If Scenario Analysis module to simulate changes in average lead time.

> **Note:** This project uses a synthetic dataset created for educational and portfolio demonstration purposes. It does not represent actual company operational data.

---

## Dashboard Previews


### 01. Executive Overview

![Executive Overview](Dashboard%20Previews/01_Executive_Overview.png)

### 02. Inventory Intelligence

![Inventory Intelligence](Dashboard%20Previews/02_Inventory_Intelligence.png)

### 03. Logistics Performance

![Logistics Performance](Dashboard%20Previews/03_Logistics_Performance.png)

### 04. What-If Scenario Analysis

![What-If Analysis](Dashboard%20Previews/04_What_If_Analysis.png)

### 01. Executive Overview

**Key Highlights:**
- Total Orders
- Total Units Shipped
- Order Fill Rate
- On-Time Delivery
- Average Lead Time
- Total Transportation Cost
- Monthly Order Trends
- Regional Order Performance
- Delivery Status Distribution

### 02. Inventory Intelligence

**Key Highlights:**
- Total Inventory on Hand
- Stockout Risk Rate
- Inventory Turnover
- Reorder Alert Count
- Inventory by Product Category
- Inventory by Warehouse
- Inventory Reorder Status by Region
- Reorder Risk by Product Category

### 03. Logistics Performance

**Key Highlights:**
- Delayed Orders
- On-Time Delivery
- Average Lead Time
- Total Transportation Cost
- Warehouse Fulfillment Performance
- Transportation Cost by Region
- Delivery Status Distribution
- Delayed Orders by Region
- Average Lead Time by Shipping Mode
- Monthly Transportation Cost Trend

### 04. What-If Scenario Analysis

**Key Highlights:**
- Interactive Lead Time Adjustment Parameter
- Scenario Average Lead Time
- Lead Time Change
- Scenario Lead Time by Warehouse
- Scenario Lead Time by Shipping Mode

The parameter allows users to simulate lead-time adjustments from -5 to +5 days. The results are illustrative calculations, not actual delivery forecasts.

---

## Business Objectives

- Monitor order volume and shipment performance.
- Evaluate order fill rates and on-time delivery.
- Identify inventory below reorder thresholds.
- Compare warehouse fulfillment performance.
- Analyze transportation costs across regions and shipping modes.
- Evaluate supplier ratings and delivery performance.
- Identify delayed orders and potential logistics bottlenecks.
- Simulate lead-time adjustments using Tableau parameters.

---

## Dataset Information

| Attribute | Description |
|---|---|
| Dataset | supply_chain_dataset.csv |
| Total Records | 1,000 |
| Total Columns | 20 |
| Regions | 4 |
| Warehouses | 8 |
| Products | 20 |
| Suppliers | 6 |
| Shipping Modes | 4 |
| Date Range | January 2025 – December 2026 |
| Currency | INR (₹) |

---

## Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Orders | Measures order volume |
| Order Fill Rate | Measures fulfillment of ordered quantities |
| On-Time Delivery | Evaluates delivery reliability |
| Average Lead Time | Monitors average lead time |
| Transportation Cost | Measures logistics expenditure |
| Delayed Orders | Identifies delayed orders |
| Inventory Reorder Risk | Highlights replenishment attention areas |
| Inventory Turnover | Provides a simplified inventory movement indicator |
| Supplier Rating | Evaluates supplier ratings |

---

## Tools and Technologies

- Tableau Desktop
- Microsoft Excel
- CSV Dataset
- Tableau Calculated Fields
- Tableau Parameters
- Interactive Data Visualization
- Git and GitHub
- Business Intelligence and Visual Analytics

---

## Repository Structure

```text
AI-Driven Supply Chain Control Tower & Operational Intelligence Dashboard/
│
├── Data/
│   └── supply_chain_dataset.csv
│
├── Tableau_Workbook/
│   └── Supply_Chain_Control_Tower.twbx
│
├── Dashboard_Previews/
│   ├── 01_Executive_Overview.png
│   ├── 02_Inventory_Intelligence.png
│   ├── 03_Logistics_Performance.png
│   └── 04_What_If_Analysis.png
│
├── Documentation/
│   ├── Project_Objectives.md
│   ├── KPI_Definitions.md
│   └── Business_Insights.md
│
├── Outputs/
│
├── README.md
└── .gitignore
```

---

## Business Value

This project demonstrates how interactive analytics can support:

- Supply chain performance monitoring.
- Inventory replenishment planning.
- Warehouse performance evaluation.
- Logistics cost analysis.
- Supplier performance assessment.
- Operational scenario analysis.

---

## Project Limitations

- The dataset is synthetic and not sourced from a real company.
- Inventory below reorder level represents replenishment risk, not confirmed zero-inventory stockouts.
- Inventory turnover is a simplified analytical proxy.
- Warehouse fulfillment represents units shipped divided by units ordered, not physical warehouse capacity utilization.
- What-If analysis does not predict actual delivery outcomes.

---

## Author

**Emil Sara Sebastian**

Bachelor of Commerce | Tableau Analytics | Financial & Business Analytics

This project was developed as part of continuous learning and practical portfolio development.

---

*Turning operational data into meaningful business intelligence.*