# Bike Store Sales – Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on a bike retail sales dataset to identify sales trends, customer demographics, product performance, and business opportunities.

The analysis covers sales data from 2011 to 2016 across different countries and product categories.

## Objectives
- Inspect and understand the dataset.
- Identify and handle missing values.
- Calculate descriptive statistics.
- Analyze monthly and quarterly revenue trends.
- Explore customer age groups and gender distribution.
- Identify the top 10 best-selling products.
- Compare revenue across product categories.
- Analyze correlations between numerical variables.
- Identify additional business insights.

## Dataset
**Dataset:** Bike Store Sales in Europe

**Source:** [Kaggle – Sales Data CSV](https://www.kaggle.com/datasets/serhatabuk/sales-data-csv)

**Original dataset size:** 113,036 rows and 18 columns.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure
```text
DataAnalytics-L1-EDARetailSales/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── retail_sales_eda.ipynb
│
├── outputs/
│   └── charts/
│
├── screenshots/
│
├── README.md
└── requirements.txt
```

## Analysis Performed
1. Data Loading and Initial Inspection
2. Missing Values Analysis
3. Descriptive Statistics
4. Monthly and Quarterly Sales Trends
5. Customer Demographics Analysis
6. Top 10 Best-Selling Products
7. Revenue by Product Category
8. Correlation Heatmap
9. Profit Margin Analysis

## Key Findings
- Adults aged 35–64 represent the largest age group in sales records.
- Male and female sales records are relatively balanced.
- Water Bottle - 30 oz. is the best-selling product by quantity.
- Bikes generate approximately 72.46% of total revenue.
- Accessories have the highest profit margin at 58.62%.
- Revenue and Cost have a very strong positive correlation.

## Business Recommendations
1. Increase accessory sales through promotions and product bundles.
2. Maintain sufficient inventory of popular bike products.
3. Develop targeted marketing campaigns for the largest customer age group.

## How to Run the Project
1. Clone or download this repository.
2. Install the required Python packages:
   `pip install -r requirements.txt`
3. Open the project in VS Code.
4. Open `notebooks/retail_sales_eda.ipynb`.
5. Run the notebook cells in order.