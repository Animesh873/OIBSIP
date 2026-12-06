# Data Cleaning: Cafe Sales Dataset

- **Intern:** Animesh Upadhyay
- **Track:** Data Analytics
- **Task:** Level 1 – Cleaning Data
- **Organisation:** Oasis Infobyte

## Objective
Transform a deliberately messy café sales dataset into a clean, analysis-ready dataset, documenting every cleaning decision.

## Dataset
Cafe Sales – Dirty Data for Cleaning Training (Kaggle), 10,000 transactions and 8 columns: Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## What I Did
1. **Data quality report:** checked shape, data types, missing values and duplicates.
2. **Hidden missing values:** found 3,256 "ERROR"/"UNKNOWN" placeholders and converted them to real missing values.
3. **Missing data handling:** recovered values exactly using Total Spent = Quantity × Price Per Unit and the fixed menu prices; dropped 26 unrecoverable rows; filled categorical gaps with "Unknown"; kept missing dates as missing.
4. **Standardisation and data types:** consistent category labels; numbers and dates converted to proper types.
5. **Outlier detection:** IQR method; the 268 flagged values (25.00 = 5 × 5.00) are valid large orders and were retained.
6. **Before vs. after summary** table.
7. **Saved** the cleaned dataset.

## Results
| Metric | Before | After |
|---|---|---|
| Rows | 10,000 | 9,974 |
| Missing values (NaN) | 6,826 | 460 (dates only) |
| Placeholder values (ERROR/UNKNOWN) | 3,256 | 0 |
| Duplicate rows | 0 | 0 |
| Columns with correct data type (of 8) | 4 | 8 |

## Files
- `data_cleaning.ipynb` – full notebook with code and written justifications
- `dirty_cafe_sales.csv` – original dataset
- `cleaned_cafe_sales.csv` – cleaned output

## How to Run
Install dependencies (`pip install pandas numpy matplotlib seaborn jupyter`), open `data_cleaning.ipynb` in Jupyter and run all cells. Keep the CSV file in the same folder as the notebook.