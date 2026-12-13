# KPI Definitions

This document explains the key performance indicators used in the Supply Chain Control Tower dashboard.

| KPI | Definition | Business Purpose |
|---|---|---|
| Total Orders | Distinct count of Order_ID | Measures order volume |
| Total Units Ordered | Sum of Units_Ordered | Measures customer demand |
| Total Units Shipped | Sum of Units_Shipped | Measures shipment volume |
| Order Fill Rate (%) | Total Units Shipped / Total Units Ordered × 100 | Measures order fulfillment |
| On-Time Delivery (%) | On-time orders / Total Orders × 100 | Measures delivery reliability |
| Average Lead Time | Average of Lead_Time_Days | Measures average lead time |
| Total Transportation Cost | Sum of Transportation_Cost | Measures logistics expenditure |
| Delayed Orders | Distinct count of delayed Order_ID | Identifies delayed orders |
| Delayed Delivery (%) | Delayed Orders / Total Orders × 100 | Measures delay frequency |
| Average Supplier Rating | Average of Supplier_Rating | Evaluates supplier ratings |
| Stockout Risk Rate (%) | Records below reorder level / Total records × 100 | Highlights replenishment risk |
| Inventory Turnover | Units Shipped / Average Inventory on Hand | Provides a simplified inventory movement indicator |
| Reorder Alert Count | Distinct orders with inventory below reorder level | Identifies affected orders |
| Shipment Gap | Units Ordered − Units Shipped | Measures the fulfillment gap |
| Shipment Gap (%) | Shipment Gap / Units Ordered × 100 | Measures the unfulfilled share |

## What-If Scenario Metrics

### Scenario Average Lead Time
Calculates average lead time after applying the selected parameter adjustment.

### Lead Time Change (Days)
Calculates the difference between scenario average lead time and original average lead time.

### Lead Time Adjustment Parameter
Allows users to simulate an adjustment between -5 and +5 days.

## Important Calculation Notes

- Inventory below reorder level indicates replenishment risk, not necessarily zero inventory.
- Inventory turnover is a simplified analytical proxy, not the traditional financial inventory turnover ratio.
- Reorder Alert Count represents distinct affected orders, not distinct products.
- Warehouse Fulfillment (%) represents units shipped divided by units ordered, not warehouse capacity utilization.
- What-if analysis is an illustrative simulation and is not an actual operational forecast.

All calculations are based on the project's synthetic dataset.