# Data Dictionary

The CSV contains 12 columns and 8,523 records. Descriptions below are based on the field names and observed values in the supplied file; units not documented by the source are explicitly left unspecified.

| Column | Meaning | Notes |
|---|---|---|
| Item Fat Content | Fat-content category for the item | Raw values include Low Fat, low fat, LF, Regular and reg; notebook standardizes these labels. |
| Item Identifier | Item/product code | Categorical identifier. |
| Item Type | Product category | 16 distinct categories observed. |
| Outlet Establishment Year | Year the outlet was established | Not a transaction date. |
| Outlet Identifier | Outlet code | 10 distinct outlet identifiers observed. |
| Outlet Location Type | Outlet location tier | Tier 1, Tier 2 and Tier 3. |
| Outlet Size | Outlet size category | Small, Medium and High in the supplied file. |
| Outlet Type | Outlet format/type | Includes Supermarket Type1/2/3 and Grocery Store. |
| Item Visibility | Item visibility measure | Numeric measure; unit/definition not specified in supplied files. |
| Item Weight | Item weight | Numeric; 1,463 missing values (17.2%). Unit not specified. |
| Sales | Sales value associated with the record | Numeric; currency/unit not specified. |
| Rating | Item/outlet rating value | Numeric; observed average is approximately 3.97. Scale should be confirmed with the dataset source. |

## Interpretation cautions

- One row is treated as one item/outlet record, not necessarily one customer order or one physical unit sold.
- The file contains no transaction date, customer identifier, order identifier, quantity, cost or delivery timestamp.
- Do not interpret outlet establishment year as the year in which sales occurred.
