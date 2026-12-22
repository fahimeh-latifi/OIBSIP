# Customer Segmentation Analysis

## Project Overview
This project uses RFM analysis and K-Means clustering to segment customers based on their purchasing behaviour.

## Objectives
- Analyze customer purchasing behaviour.
- Calculate Recency, Frequency, and Monetary values.
- Apply K-Means clustering.
- Identify customer segments.
- Recommend targeted marketing strategies.

## Dataset
- **Source:** UCI Online Retail Dataset
- **Original records:** 541,909
- **Records after cleaning:** 392,692
- **Number of customers:** 4,338

## Data Cleaning
- Removed rows with missing CustomerID.
- Removed rows with missing Description.
- Removed duplicate records.
- Removed cancelled invoices.
- Removed transactions with non-positive Quantity or UnitPrice.

## Descriptive Statistics

| Metric | Average |
|---|---:|
| Average Purchase Value | £417.65 |
| Purchase Frequency | 4.27 |
| Customer Lifetime Value | £2,048.69 |

*Customer Lifetime Value represents total observed customer spending during the dataset period.*

## RFM Analysis
Three behavioural features were selected:

- **Recency:** Days since the customer's last purchase.
- **Frequency:** Number of unique invoices.
- **Monetary:** Total customer spending.

## Clustering Method
- StandardScaler was used to standardize the RFM features.
- K-Means clustering was applied.
- The Elbow Method was used to select 3 clusters.

## Customer Segments

| Cluster | Customers | Recency | Frequency | Monetary |
|---|---:|---:|---:|---:|
| 0 – Inactive / At-Risk | 1,082 | 247.11 | 1.58 | £629.66 |
| 1 – Regular Customers | 3,230 | 41.45 | 4.67 | £1,849.67 |
| 2 – VIP Customers | 26 | 6.04 | 66.42 | £85,826.08 |

## Marketing Recommendations

### Cluster 0 – Inactive / At-Risk
- Send re-engagement emails.
- Offer special discounts.
- Recommend popular products.

### Cluster 1 – Regular Customers
- Offer loyalty points.
- Provide personalized recommendations.
- Encourage repeat purchases.

### Cluster 2 – VIP Customers
- Provide exclusive offers.
- Give early access to new products.
- Create VIP loyalty programs.

## Visualizations
The following charts are included in `outputs/charts/`:

1. Elbow Method
2. Recency vs Frequency
3. Frequency vs Monetary
4. Number of Customers per Cluster

## Conclusion
K-Means clustering identified three customer segments based on RFM features. The results can help businesses understand purchasing behaviour and develop targeted marketing strategies.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook