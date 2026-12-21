# Task 3: Data Cleaning – Cafe Sales Dataset

## Project Overview
The objective of this project is to clean a deliberately messy Cafe Sales dataset and prepare it for data analysis using Python, Pandas, and NumPy.

## Dataset
- **Source:** [Kaggle – Cafe Sales Dirty Data](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **Original dataset:** 10,000 rows and 8 columns.
- Two duplicate rows were intentionally added to the working copy to demonstrate duplicate removal. The original source file was kept unchanged.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Steps
1. Loaded the dataset and generated an initial data quality report.
2. Identified missing values and duplicate records.
3. Converted `ERROR` and `UNKNOWN` values into missing values.
4. Removed 2 duplicate rows.
5. Converted numerical columns to numeric data types.
6. Filled missing categorical and numerical values using mode imputation.
7. Recalculated missing `Total Spent` values using `Quantity × Price Per Unit`.
8. Converted `Transaction Date` to datetime and removed 460 rows with invalid or missing dates.
9. Detected outliers using the IQR method.
10. Retained 261 valid outliers in `Total Spent`.
11. Validated and saved the cleaned dataset.

## Cleaning Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 10,002 | 9,540 |
| Columns | 8 | 8 |
| Missing Values | 6,826 | 0 |
| Duplicate Rows | 2 | 0 |

## Project Structure

```text
DataAnalytics-L3-CleaningData/
├── data/
│   ├── raw/
│   │   └── dirty_cafe_sales.csv
│   └── processed/
│       └── cleaned_cafe_sales.csv
├── notebooks/
│   └── data_cleaning.ipynb
├── outputs/
├── README.md
└── requirements.txt
```

## Final Output
The cleaned dataset is saved at:

`data/processed/cleaned_cafe_sales.csv`

The final dataset contains 9,540 rows and 8 columns, with no missing values or duplicate records.