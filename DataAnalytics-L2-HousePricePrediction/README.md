# House Price Prediction

## Project Overview
This project predicts house sale prices using machine learning regression models. The goal is to understand which property features influence house prices and evaluate model performance.

## Dataset
- Source: Kaggle – House Prices: Advanced Regression Techniques
- Training dataset: 1,460 rows and 81 columns
- Target variable: `SalePrice`

## Tools and Technologies
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Project Workflow
1. Loaded and explored the housing dataset.
2. Examined missing values and descriptive statistics.
3. Visualized the SalePrice distribution.
4. Selected relevant features and examined correlations.
5. Handled missing values using median and most-frequent imputation.
6. Applied One-Hot Encoding to categorical features.
7. Split the data into training and testing sets (80/20).
8. Trained and evaluated Linear Regression, Ridge, and Lasso models.
9. Analyzed predictions, residuals, and model coefficients.

## Model Results

| Model | R² Score | RMSE |
|---|---:|---:|
| Lasso Regression | 0.8959 | 28,258 |
| Linear Regression | 0.8725 | 31,277 |
| Ridge Regression | 0.8454 | 34,435 |

Lasso Regression achieved the best performance among the three tested models on the test dataset.

## Project Outputs
The `outputs/charts/` folder contains:
- Actual vs Predicted plot
- Residual plot
- Correlation heatmap

## How to Run
1. Install the required packages:
   `pip install -r requirements.txt`
2. Open `notebooks/house_price_prediction.ipynb` in Jupyter Notebook.
3. Run the notebook cells in order.