# Wine Quality Prediction

## Project Overview
This project uses machine learning classification algorithms to predict wine quality categories based on physicochemical properties of red and white wines.

## Dataset
The dataset was obtained from the UCI Wine Quality Dataset.

- Red wine samples
- White wine samples
- Total records: 6,497
- Total features: 11 chemical properties and wine type
- Target: Wine quality category

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Loaded and combined red and white wine datasets.
2. Inspected dataset structure, missing values, duplicates, and quality distribution.
3. Performed Exploratory Data Analysis (EDA).
4. Created distribution plots and a correlation heatmap.
5. Grouped wine quality scores into three categories:
   - Low: 3–5
   - Medium: 6
   - High: 7–9
6. Split the data using stratified train-test splitting.
7. Applied feature scaling and categorical encoding.
8. Trained three classification models:
   - Random Forest
   - SGD Classifier
   - Support Vector Classifier (SVC)
9. Evaluated models using accuracy, classification reports, and confusion matrices.
10. Analyzed Random Forest feature importance.

## Model Performance

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Random Forest | 72.92% | 72.80% |
| SVC | 59.38% | 59.14% |
| SGD Classifier | 53.23% | 51.99% |

## Key Findings

- Random Forest achieved the best overall performance.
- Alcohol was the most important feature.
- Density and volatile acidity were also important predictors.
- The dataset had an uneven distribution of quality categories.

## Conclusion

Random Forest was the best-performing model, achieving 72.92% accuracy and a 72.80% macro F1-score. It is the recommended model among the three tested algorithms for this classification task.

Further model tuning and independent testing are recommended before real-world deployment.

## Project Structure

```text
DataAnalytics-L2-WineQualityPrediction/
├── data/
│   └── raw/
│       ├── winequality-red.csv
│       └── winequality-white.csv
├── notebooks/
│   └── wine_quality_prediction.ipynb
├── outputs/
│   ├── charts/
│   └── model_comparison.csv
├── README