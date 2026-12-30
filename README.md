<div align="center">

# Superstore Sales Dashboard

**An interactive Excel project by Kartavya Patel**

[Open the Excel workbook](./Kartavya_exceldashboard.xlsx) · [Explore the findings](#what-the-numbers-show) · [Try the filters](#try-the-dashboard)

</div>

![Animated monthly sales chart for 2014–2017, with $1.14 million in sales and $128,373 in profit](assets/sales.svg)

## What the numbers show

**Furniture and Office Supplies were only $4,048 apart in sales. Why did Office Supplies earn six times as much profit?** The difference shows up in their margins. Office Supplies kept about 16 cents per dollar of sales. Furniture kept less than 3 cents.

| Category | Sales | Profit | Profit margin |
| :--- | ---: | ---: | ---: |
| Technology | $429,328.62 | $63,006.38 | 14.68% |
| Office Supplies | $357,559.10 | $56,091.08 | 15.69% |
| Furniture | $353,511.00 | $9,275.18 | 2.62% |
| **All categories** | **$1,140,398.72** | **$128,372.64** | **11.26%** |

The **West** led all four regions with $359,806.55 in sales and $48,059.49 in profit.

## Try the dashboard

1. Download [Kartavya_exceldashboard.xlsx](./Kartavya_exceldashboard.xlsx) and open it in desktop Excel.
2. On **Dashboard**, select **Furniture** in the category slicer. Check the profit margin, then switch to **Office Supplies**.
3. Drag across the date timeline to compare periods. Use the clear-filter icon on each control to return to the full sample.
4. Open **Product summary** to compare sales, profit and units sold by product and subcategory.

<details>
<summary><strong>How the data was cleaned</strong></summary>

The project uses the first 5,000 sales lines from the [Superstore dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final). I added 20 copies for a duplicate-removal exercise.

| Worksheet | What to check |
| --- | --- |
| **raw data** | Filter **Cleaning check** to **Duplicate** to find the extra copies among 5,020 rows. |
| **Sales data** | Each of the 5,000 rows has a unique row ID. One order can contain several products, so order IDs can repeat. |
| **Product summary** | PivotTables group individual sales lines by product and subcategory. |
| **Dashboard** | Charts and summary figures show sales, profit, units and margin over time. |

**Data check** — The saved shipping-mode summary totals $1,148,138.19, which is $7,739.47 above the cleaned sales total. The figures and chart in this README use the cleaned monthly and category summaries.

</details>

<details>
<summary><strong>Excel formulas explained</strong></summary>

| Formula | Purpose |
| --- | --- |
| `=IFERROR([@Profit]/[@Sales],0)` | Calculates the profit margin on each sale. |
| `=IF([@Profit]<0,"Loss",IF([@Profit]=0,"Break-even","Profit"))` | Labels the result of each sale. |
| `=TEXT([@[Order Date]],"yyyy-mm")` | Groups dates by year and month. |

To calculate the overall margin, divide total profit by total sales. This gives larger transactions the right weight.

</details>
