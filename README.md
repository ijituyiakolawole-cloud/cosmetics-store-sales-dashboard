# Cosmetics Store Sales & Profit Dashboard

An interactive Power BI dashboard analysing one year of estimated sales for a cosmetics retail store in Nigeria (November 2025 to October 2026).

![Dashboard preview](Dashboard.png)

## Important note about the data

This project uses an **estimated (simulated) dataset**, not real transaction records. I built it from my own knowledge of how the store trades: typical daily sales, which days and months are busiest, how sales split across product categories, and realistic price ranges for each category. Profit is calculated assuming the store sells at a 25% markup on cost.

Because the data is modelled on my assumptions, the findings below describe **what the model shows**, not new discoveries about the real business. The purpose of the project is to demonstrate the workflow: building a dataset, loading and checking it in Power BI, designing a dashboard and turning the numbers into business recommendations. With real sales records, the same dashboard could be reused as it is.

## Business questions

1. Which product categories bring in the most revenue and profit?
2. Which days of the week are busiest?
3. How do sales change across the year, and when are the peak months?
4. How much profit does the store make, and where does it come from?

## Tools used

- Power BI Desktop (dashboard, slicer, KPI cards)
- Python (pandas, NumPy) to generate the estimated dataset
- CSV as the data source

## The dataset

File: `cosmetics_store_estimated_sales_Nov2025_Oct2026.csv`

- 4,306 sales lines across 1 Nov 2025 to 31 Oct 2026 (Monday to Saturday, closed Sundays)
- Columns: `Sale_ID`, `Date`, `Day_Name`, `Month`, `Year`, `Category`, `Quantity`, `Unit_Price`, `Revenue`, `Unit_Cost`, `Total_Cost`, `Profit`
- Seven categories: Body Cream, Soaps, Oils, Face Wash, Scrubs, Body Butter, Others
- Unit cost is calculated as unit price divided by 1.25 (25% markup on cost)

## Dashboard features

- Three KPI cards: Total Revenue, Estimated Profit, Items Sold
- Revenue by Category (bar chart)
- Revenue by Day of Week (column chart)
- Monthly Revenue Trend (line chart)
- Category slicer that filters the whole dashboard

## Key findings (from the model)

1. **Two categories carry the store.** Body Cream (₦9.4M) and Soaps (₦8.0M) make up about 58.7% of the ₦29.6M total revenue.
2. **Soaps win on volume, body cream wins on value.** Soaps sold 2,321 items at about ₦3,400 each, while Body Cream sold 1,178 items at about ₦8,000 each.
3. **Friday and Saturday are the money days.** Together they bring in about 44% of revenue. Saturday (₦7.3M) earns about 2.3 times as much as Monday (₦3.2M).
4. **December is the peak month** at ₦3.53M, about 92% above the slowest month (February, ₦1.84M). March, April, July and September form a second tier at roughly ₦2.7M to ₦2.8M.
5. **Estimated profit is about ₦5.9M, a 20% margin.** Body Cream contributes the most profit (₦1.88M) and Body Butter the least (₦0.31M).

## Recommendations (if these patterns held in real data)

- Build up stock of Body Cream and Soaps ahead of November and December.
- Make sure the shop is fully staffed and stocked on Fridays and Saturdays.
- Test promotions on Mondays to lift the slowest day.
- Review low-profit lines such as Body Butter before reordering in bulk.

## How to open the dashboard

1. Download `Cosmetic Dashboard.pbix` from this repository.
2. Open it in Power BI Desktop (Windows).
3. If Power BI asks for the data source, point it to the CSV file in this repository.

## Limitations and next steps

- The data is estimated, so findings are only as good as the assumptions behind them.
- A real version would use actual point-of-sale records, include stock and supplier cost data, and track customer or basket-level behaviour.
- Next step: rebuild the same dashboard on real, anonymised records from a business.

## About me

**Akolawole Ijituyi** — aspiring data analyst.
Completed the Udemy course *Data Analysis for Beginners* (November 2026).
LinkedIn: www.linkedin.com/in/akolawole-ijituyi-571158321
