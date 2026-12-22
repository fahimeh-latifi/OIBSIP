# Task 4: Sentiment Analysis

## Project Overview
This project uses machine learning to classify tweets into three sentiment categories:
- Positive
- Negative
- Neutral

The goal is to analyze text data and identify the sentiment expressed in each tweet.

## Technologies Used
- Python
- Pandas and NumPy
- NLTK
- Scikit-learn
- Matplotlib and Seaborn
- WordCloud
- Jupyter Notebook

## Dataset
The project uses the Twitter Sentiment dataset (`Tweets.csv`), containing tweet text and sentiment labels.

The original dataset contains 27,481 rows. After removing rows with missing text and empty cleaned text, 27,422 rows remained for analysis.

## Project Workflow
1. Load and inspect the dataset.
2. Analyze the sentiment class distribution.
3. Clean and preprocess tweet text.
4. Convert text into numerical features using TF-IDF.
5. Split the data into training and testing sets (80/20).
6. Train Naive Bayes and Logistic Regression classifiers.
7. Evaluate both models using accuracy, precision, recall, F1-score, and confusion matrices.
8. Visualize sentiment distribution and word clouds.
9. Analyze five misclassified examples.

## Model Results

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Naive Bayes | 64.07% | 0.63 |
| Logistic Regression | 69.17% | 0.69 |

Logistic Regression achieved better overall performance.

## Conclusion
The project demonstrates how machine learning and text preprocessing can be used for sentiment classification. The results can support applications such as customer feedback analysis, product review monitoring, and social media opinion analysis.

## Project Structure
```text
DataAnalytics-L4-SentimentAnalysis/
│
├── data/
│   └── raw/
│       └── Tweets.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── outputs/
│
├── README.md
└── requirements.txt
```