# Supply Chain & Marketing Performance Analysis

An end-to-end analysis of 500 orders to find where an electronics retailer loses profit across **suppliers, warehouses, discounts and marketing channels**, with recommendations tied to the numbers.

> **Note:** The dataset is **simulated** for practice. Findings demonstrate the analytical method, not real market facts.

## Business Problem
Profit margin is only **7.4%** on INR 25.8M revenue, and just **52.6%** of orders arrive within the 10-day delivery promise. Which suppliers, channels and pricing decisions drive this?

## Dataset
`supply_chain_marketing_500.csv` — 500 orders, 23 columns.

| Area | Columns |
|---|---|
| Sales | Order_ID, Order_Date, Product, Quantity, Unit_Price_INR, Discount_Pct, Revenue_INR, COGS_INR, Profit_INR |
| Supply chain | Supplier, Warehouse, Region, Supplier_Lead_Time_Days, Delivery_Time_Days, Promised_Delivery_Days, On_Time, Defective_Units_Flag, Stock_On_Hand, Reorder_Level, Shipping_Cost_INR |
| Marketing | Marketing_Channel, Marketing_Spend_INR |
| Customer | Customer_Rating |

## Tools
Excel (formula-driven analysis and charts), Tableau Public (dashboard), Python/pandas (optional extension), PowerPoint (presentation).

## Approach
1. Checked data types, dates, duplicates and missing values.
2. Built KPIs: revenue, profit, margin, on-time rate, defect rate, rating.
3. Compared performance by marketing channel, supplier, product, warehouse and discount level.
4. Linked delivery delays to customer ratings.
5. Wrote recommendations with expected impact.

## Key Findings
- **Discounts:** orders at 15% and 20% discount have margins of **-1.2%** and **-4.6%**, with no lift in quantity per order (about 3.5).
- **Suppliers:** Supplier C has a **0% on-time rate** and a 14.6-day average lead time (rating 2.7). Supplier D has the highest defect rate (**8.4%**).
- **Marketing:** Email returns INR 20.7 revenue per INR 1 spent; Influencer returns only INR 8.3 and has a 2.3% margin.
- **Customer impact:** on-time orders average a **4.76** rating versus **3.51** for late orders.
- **Warehouses:** Kolkata (32%) and Delhi (45%) have the weakest on-time rates; Bengaluru leads (65%).

## Recommendations
1. Re-source or dual-source away from Supplier C; run a quality audit on Supplier D.
2. Cap discounts at 10% and review margin by discount band monthly.
3. Shift influencer budget to Email and Social Media, testing before scaling.
4. Hold safety stock in Kolkata and Delhi, or serve them from nearer hubs.

## Repository Structure
```
├── supply_chain_marketing_500.csv
├── supply_chain_marketing_analysis.xlsx
├── Supply_Chain_Marketing_Presentation.pptx
└── README.md
```

## Dashboard
Tableau Public: [View Dashboard](https://public.tableau.com/views/SupplyChainMarketingAnalysis/SupplyChainMarketingPerformance?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
## Limitations and Next Steps
- Simulated data; validate on a real dataset (for example DataCo Smart Supply Chain or Olist).
- Add demand forecasting and reorder-point optimisation in Python.
- Test whether supplier differences remain after controlling for warehouse and product.

## Author
Vedhamurthy R| vvedhamurthyr@gmail.com | LinkedIn: linkedin.com/in/vedhamurthy-r-5645b0295
