# 02 — Data Modeling, Reports & Measures

Continues the Assignment 1 model with updated store and customer files.

## Data model
- Set up relationships between the fact and lookup tables.
- Built a **Calendar** table (Date, DateKey, Year, Month, Quarter) and added a **Season** column (Spring / Summer / Autumn / Winter) with a Season Number column for sorting.

## DAX measures
| Measure | Logic |
|---|---|
| Total Sales Amount | `SUM(Extended Amount)` |
| Total Product Cost | `SUM(Total Product Cost)` |
| Total Sales Plan | `SUM(Sales Plan)` |
| Total Quantity Sold | `SUM(Order Quantity)` |
| Average Sales Amount | `AVERAGE(Extended Amount)` |
| Number of Orders | `DISTINCTCOUNT(Sales Order Number)` |
| Number of Customers | `DISTINCTCOUNT(CustomerKey)` |
| Profit | `[Total Sales Amount] - [Total Product Cost]` (built from other measures) |
| Profit Margin % | two versions: `DIVIDE()` and the `/` operator |
| Sales Plan Achievement % | `DIVIDE([Total Sales Amount], [Total Sales Plan])` |

### `DIVIDE()` vs `/`
Both return the same result when the denominator is valid. When the denominator is zero or blank, `/` returns *Infinity* or *NaN*. For example, Corporate HQ has a sales plan but no sales. `DIVIDE()` returns BLANK (or an alternate result) instead, so it is the safer choice for ratios in business reports.

## Screenshots

**Sales Overview**
![Sales overview](screenshots/sales_overview.png)

**Margin Comparison: DIVIDE vs /**
![Margin comparison](screenshots/margin_comparison.png)

**Data model with Calendar**
![Model view](screenshots/model_view.png)

**Calendar table with Season**
![Calendar](screenshots/calendar_season.png)

## Notes on the data
- **Country slicer:** in `Sales Territory_data`, four Kazakhstan regions (Astana, Central, West and South Kazakhstan) have an empty Country value. In the Sales Overview screenshot the slicer has this blank value selected, so the cards show only those four regions (23bn ₸ instead of 53bn ₸ in total).
- **Sales plan scale:** the course sales plan (about 1.1bn ₸ for 2017–2020) is far smaller than actual sales (about 53bn ₸). The plan also changes scale between years: about 909M ₸ in 2017 and about 91M ₸ in 2018. Sales Plan Achievement % therefore shows values in the thousands of percent. This comes from the source data, not from the DAX.

## Files
- `Assignment2_Data_Modeling_Measures.pbix`
- `data/`: updated store CSV files and `New_Customer_Data.xlsx` (the other sources are in [`01-data-model-extension/data`](../01-data-model-extension/data))
