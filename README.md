# DMart Sales Analysis — Excel + Power BI

Sales performance analysis of 1,000,000 DMart transaction records (Jan 2023 – Jan 2025), built with Microsoft Excel and Power BI Desktop.

## Dashboard

A 4-page premium dark neon-green Power BI dashboard:

1. **Executive Overview** — KPI cards, monthly sales trend, sales by customer type, sales by product category
2. **Category Analysis** — category sales, share, units and average transaction value
3. **Customer Analysis** — Premium / Member / Regular comparison
4. **Time Analysis** — sales trend over time and sales by hour

## Key numbers

| Metric | Value |
|---|---|
| Total Sales | Rs. 765.09M (Rs. 76.51 crore) |
| Total Transactions | 1.00M |
| Units Sold | 3.00M |
| Avg Transaction Value | Rs. 765.09 |

## Dataset

- Source: Kaggle — [DMart Sales Data](https://www.kaggle.com/datasets/nafisansari/dmart-sample-dataset) (MIT licence, synthetic sample data — not DMart internal records)
- 1,000,000 rows x 8 columns: Date, Time, CustomerType, ProductCategory, UnitPrice, Quantity, Total, FullName
- 5 product categories, 3 customer types, 400 repeating customer names

## Process

1. **Data inspection** — data dictionary, column profile, grain analysis (one row = one single-category transaction record; no invoice ID)
2. **Data quality check** — 0 missing values, 0 exact duplicates, consistent categories, no invalid values; found the clock time inside `Date` disagreed with the separate `Time` column on 999,316 rows
3. **Cleaning (Excel)** — chose `Date` as the single time source, split into `TransactionDate` + `Hour`, dropped the conflicting `Time` column, trimmed text, validated totals (Total = UnitPrice x Quantity on every row)
4. **Analysis** — monthly / category / customer / hourly summaries
5. **Power BI dashboard** — 4 report pages with KPI cards and charts

## Findings

- Category sales are nearly identical (each about 20% share) and customer types split almost exactly in thirds — a clear fingerprint of synthetic, evenly generated data, so strong business-pattern claims are not supported.
- Sales were flat year over year: Rs. 37.73 crore (2023) vs Rs. 37.88 crore (2024), about +0.4%.
- No store, product, discount, cost or profit columns exist, so store performance and profitability cannot be analysed from this dataset.

## Tools

Microsoft Excel · Power BI Desktop · Kaggle dataset
