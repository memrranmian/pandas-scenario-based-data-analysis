# Pandas Scenario-Based Data Analysis: Airbnb, Olist E-Commerce & Netflix

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-Excel%20Reporting-217346)

A comprehensive, end-to-end **Data Analytics** portfolio project demonstrating real-world data cleaning, wrangling, multi-table merging, aggregation, reshaping, and automated reporting across three industry-grade datasets using **Python**, **Pandas**, **NumPy**, and **Jupyter Notebooks**.

---

## Project Structure

```text
├── Question 1/
│   ├── AB_NYC_2019.csv
│   ├── Question_1_Airbnb_Analysis.ipynb
│   ├── cleaned_AB_NYC_2019.csv
│   ├── cleaned_AB_NYC_2019.xlsx
│   └── airbnb_summary_report.json
├── Question 2/
│   ├── olist_*.csv (8 relational datasets)
│   ├── Question_2_Ecommerce_Analytics.ipynb
│   ├── cleaned_merged_ecommerce.csv
│   ├── ecommerce_business_report.xlsx
│   └── top_product_categories.json
├── Question 3/
│   ├── netflix_titles.csv
│   ├── Question_3_Netflix_Analysis.ipynb
│   ├── cleaned_netflix_titles.csv
│   ├── netflix_content_summary.xlsx
│   └── netflix_country_distribution.json
└── README.md
```

---

## Scenarios & Key Techniques

### 1. Airbnb Property Rental & Market Analysis (`Question 1/`)
- **Dataset:** New York City Airbnb Open Data (`AB_NYC_2019.csv`)
- **Operations:** Data inspection (`head`, `tail`, `info`, `dtypes`), Series attributes, `loc`/`iloc` indexing, missing value imputation (`isna`, `fillna`), duplicate & outlier removal, conditional categorization (`np.select`), `groupby().agg()`, `pivot_table`, `crosstab`, `melt`, and exporting to **CSV**, **Excel**, and **JSON**.

### 2. E-Commerce Order, Customer & Seller Analytics (`Question 2/`)
- **Dataset:** Brazilian E-Commerce Public Dataset by Olist (8 relational CSVs)
- **Operations:** Multi-table relational joins (`pd.merge` with `inner`, `left`, `right`, `outer`, and `indicator=True`), `pd.concat`, datetime feature engineering (`delivery_days`), revenue & AOV aggregation, delivery delay vs. review score analysis, `pivot_table`, `crosstab`, `melt`, and multi-sheet **Excel** reporting.

### 3. Netflix Content Catalogue & Streaming Platform Analysis (`Question 3/`)
- **Dataset:** Netflix Movies and TV Shows (`netflix_titles.csv`)
- **Operations:** Index management (`set_index`), regex extraction (`str.extract`), datetime parsing (`pd.to_datetime`, `.dt.year`, `.dt.month`), categorical type optimization, conditional era classification (`Recent`, `Mid-Period`, `Classic`), director & country aggregations, `pivot_table`, `crosstab`, `melt`, and **CSV/Excel/JSON** exports.

---

## Tech Stack & Libraries
- **Language:** Python 3
- **Data Manipulation & Analysis:** `pandas`, `numpy`
- **Reporting & Serialization:** `openpyxl` (`.xlsx`), `json` (`.json`), CSV (`.csv`)
- **Environment:** Jupyter Notebook (`.ipynb`)

---

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/pandas-scenario-based-data-analysis.git
   cd pandas-scenario-based-data-analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy openpyxl jupyter
   ```
3. Open any notebook in JupyterLab / VS Code and run all cells.
