# 📊 E-Commerce Sales Performance Dashboard

A Power BI dashboard analyzing apparel e-commerce sales — order volume, revenue, fulfilment/courier performance, and product mix by category and size — built to demonstrate data modeling and dashboard design skills for a data analytics portfolio.

## Project Overview

This dashboard analyzes order-level e-commerce sales data (Order ID, Date, Category, Size, Amount, Courier Status, Fulfilment, B2B flag, ship-country) and covers:

- **Executive KPIs**: Total Revenue (Amount), Order Count, Category Mix
- **Category performance**: revenue and order share by product category (Set, Kurta, Western Dress, Top, Ethnic Dress, Blouse, Bottom, Saree)
- **Size distribution**: order count by size (S–6XL, Free)
- **Fulfilment & logistics**: courier status, B2B vs. B2C split, fulfilled-by breakdown, shipment trend over time
- **Geography**: order/currency mix by ship-country

## Tech Stack

- **Power BI Desktop** — data modeling and visuals
- **Power Query** — data cleaning and transformation

## Repository Structure

```
sales-dashboard/
├── data/
│   └── data_dictionary.md      # Field definitions for the dataset
├── powerbi/
│   ├── DAX_measures.md         # DAX measures used
│   ├── dashboard_guide.md      # Notes on how the report is structured
│   └── SalesPerformanceDashboard.pbix   # (add your .pbix file here)
├── images/
│   ├── dashboard-page1.png     # Courier status & fulfilment overview
│   ├── dashboard-page2.png     # Revenue & category breakdown
│   └── dashboard-page3.png     # Shipment trends & logistics
└── README.md
```

## Dataset

Order-level e-commerce sales data for an apparel business, covering the period shown in the dashboard (late March–April 2022 shipments). See `data/data_dictionary.md` for full field definitions.

| Metric | Value |
|---|---|
| Total Revenue (Amount) | ~21.07M |
| Categories | Set, Kurta, Western Dress, Top, Ethnic Dress, Blouse, Bottom, Saree |
| Top 2 categories by volume | Set (37.4%), Kurta (36.0%) — together ~73% of orders |
| Sizes tracked | XS – 6XL, Free |
| Fulfilment types | Amazon-fulfilled, Easy Ship |
| B2B orders | Minority of total volume (mostly B2C) |

## How This Was Built

1. Cleaned and modeled the raw order data in Power Query.
2. Built category, size, and fulfilment breakdowns as the core analysis views.
3. Added courier status and shipment-date trend charts to track logistics performance.
4. Iterated on the layout to remove redundant/broken visuals and simplify multi-measure charts (see notes in `powerbi/dashboard_guide.md`).

## Key Insights

- **Set and Kurta dominate the catalog**: together they account for ~73% of all orders (37.4% + 36.0%), with Western Dress a distant third (~18%).
- **Revenue is highly concentrated**: total revenue is ~21.07M, with the top categories driving the large majority of it — the long tail (Blouse, Bottom, Saree) contributes under 1% combined.
- **B2C dominates over B2B**: the large majority of orders are B2C, with B2B representing a small slice of volume.
- **Fulfilment is split across two channels**: Amazon-fulfilled and Easy Ship, worth comparing for delivery performance differences.
- *(Add a data-driven note on courier status — e.g. % delivered vs. cancelled/RTO — once that chart is cleaned up.)*

## Screenshots

![Fulfilment & Courier Overview](images/dashboard-page1.png)
![Revenue & Category Breakdown](images/dashboard-page2.png)
![Shipment Trends & Logistics](images/dashboard-page3.png)

## Skills Demonstrated

`Data Modeling` `Power Query / ETL` `Data Visualization` `KPI Design` `Category & Cohort Analysis` `Business Analysis`

---
*Portfolio project — dashboard built in Power BI Desktop on order-level e-commerce sales data.*
