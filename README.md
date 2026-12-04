# Retail Outlet Sales Analysis (Blinkit-labelled repository)

A Python exploratory data analysis project examining sales patterns across item categories and retail outlet characteristics.

> **Important dataset clarification:** The repository is named **Blinkit Analysis**, but the uploaded CSV contains generic retail outlet fields such as Outlet Type, Outlet Location Type, Outlet Establishment Year, Item Type and Sales. It does not contain Blinkit-specific customer, order, transaction-date, inventory or delivery fields. The analysis therefore describes the supplied retail outlet dataset and does not claim to measure Blinkit's quick-commerce performance.

## Project objective

- Profile and validate the supplied dataset.
- Standardize inconsistent product fat-content labels.
- Calculate headline sales and rating metrics.
- Compare sales across item categories, fat content, outlet types, outlet tiers and outlet sizes.
- Translate descriptive patterns into business questions while documenting analytical limitations.

## Dataset at a glance

| Attribute | Value |
|---|---:|
| Records | 8,523 |
| Columns | 12 |
| Total sales (dataset units) | 1,201,681.48 |
| Average sales per record | 140.99 |
| Average rating | 3.97 / 5 |
| Missing item-weight values | 1,463 (17.2%) |

The currency/unit represented by the Sales field is not documented in the files, so the project intentionally reports sales in **dataset units** rather than assuming a currency. The record count is not described as units sold because there is no quantity column.

## Selected findings

- Supermarket Type1 accounts for approximately **65.5%** of total sales in the supplied records.
- Tier 3 outlets account for approximately **39.3%** of total sales.
- Fruits and Vegetables (**14.8%**) and Snack Foods (**14.6%**) are the two largest item categories by sales.
- Low Fat items account for approximately **64.6%** of sales after category labels are standardized.
- Medium-sized outlets account for approximately **42.3%** of sales.

These are descriptive comparisons. They do not establish causation or outlet productivity; outlet counts and other exposure measures would be needed for that.

## Repository contents

| File | Purpose |
|---|---|
| Blinkit_Analysis_Python_Project.ipynb | Main, updated analysis notebook |
| Blinkit_Analysis_Python_Project.html | HTML export from the earlier notebook version; use the notebook as the current source of truth |
| blinkit_data.csv | Supplied raw dataset (8,523 rows × 12 columns) |
| Blinkit Analysis Business Requirements.pdf | Original business-requirements document supplied with the project |
| DATA_DICTIONARY.md | Column descriptions and interpretation notes |
| requirements.txt | Python package dependencies |

## How to run

1. Clone or download this repository.
2. Install Python 3.10 or later.
3. Install dependencies with: `python -m pip install -r requirements.txt`
4. Open Blinkit_Analysis_Python_Project.ipynb in Jupyter Notebook, JupyterLab or VS Code.
5. Run all cells from top to bottom. Keep blinkit_data.csv in the same directory as the notebook.

The notebook uses a relative file path and does not depend on a personal computer's local download directory.

## Analytical scope and limitations

The available columns support descriptive analysis of sales by product and outlet characteristics. They do **not** support:

- Monthly, quarterly or year-over-year sales trends (no transaction date).
- Customer segmentation, repeat purchase or cohort/retention analysis (no customer ID).
- Order fulfilment, delivery SLA or quick-commerce analysis (no order or delivery fields).
- Units sold, average selling price, profit or margin (no quantity, price or cost fields).
- Outlet productivity comparisons without outlet counts or other exposure measures.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Author

Ankit Kumar Tripathi

---

This is a portfolio learning project using the dataset already included in the repository. Dataset provenance and reuse permissions should be confirmed from the original dataset provider before redistribution or commercial reuse.
