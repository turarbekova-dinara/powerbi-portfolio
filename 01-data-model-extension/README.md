# 01 — Data Model Extension (Power Query)

Extending a retail sales data model (stores in Central Asia, amounts in ₸) with new data sources and cleaning everything in Power Query.

## What I did
- **Combined a folder of files:** three store CSV files (`store10`, `store11`, `store12`) loaded from one folder into a single `Stores` table, then cleaned with Trim, Clean, Split Column and data type changes.
- **Append:** stacked `SalesPlan` (2017–2019) and `SalesPlanNew` (2020) into one table, `SalesPlamCombined`, with 528 rows.
- **Merge:** added the new customer attributes from `New_Customer_Data` to `Customer_data`.
- **Unpivot:** turned the loyalty columns into two fields, `Loyalty Level` and `Loyalty Amount`.
- **Model:** connected the new tables to the existing Sales, Product, Reseller, Sales Order and Sales Territory tables.

## Screenshots

**Data model**
![Model view](screenshots/model_view.png)

**Append: SalesPlan + SalesPlanNew**
![Append](screenshots/pq_salesplan_append.png)

**Merge + Unpivot: Customer_data**
![Merge and unpivot](screenshots/pq_customer_merge_unpivot.png)

**Folder combine: Stores**
![Stores](screenshots/pq_stores_combine.png)

## Files
- `Assignment1_Store_Data_Model.pbix`: the report
- `data/`: source files (Excel, CSV, TXT)
