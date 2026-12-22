# Unveiling the Android App Market – Google Play Store Analysis

## 1. Project Overview

This project analyzes the Google Play Store ecosystem using app information and user reviews. The goal is to explore app categories, ratings, installations, pricing, and customer sentiment to identify useful insights for app developers.

## 2. Dataset

Source: [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

Two datasets were used:

- `googleplaystore.csv` – App information (10,841 original rows and 13 columns).
- `googleplaystore_user_reviews.csv` – User reviews (64,295 original rows and 5 columns).

After cleaning:
- Apps dataset: 10,358 rows.
- Reviews dataset after duplicate removal: 30,679 rows.
- Reviews with valid text: 29,692 rows.
- Reviews successfully matched with app categories: 29,639 rows.

## 3. Technologies Used

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- VADER Sentiment Analysis
- Plotly
- Jupyter Notebook

## 4. Data Cleaning

The following cleaning steps were performed:

- Identified and removed duplicate records.
- Corrected one corrupted app record.
- Handled missing metadata values.
- Converted Reviews, Installs, and Price into numeric data types.
- Converted app sizes into megabytes.
- Converted Last Updated into datetime format.
- Removed reviews with missing or empty review text.

Some missing Rating and Size values were retained rather than removed.

## 5. Analysis and Key Findings

### Category Analysis

The most saturated categories were:

- FAMILY: 1,943 apps
- GAME: 1,121 apps
- TOOLS: 843 apps

### Ratings Analysis

- Overall average rating: approximately 4.19.
- Highest average rating: EVENTS (4.44).
- Lowest average rating: DATING (3.97).

### App Size and Installs

The correlation between app size and installs was approximately 0.169, indicating a weak positive relationship.

### Pricing Analysis

- Free apps: 9,592
- Paid apps: 765
- Unknown type: 1

Approximately 92.6% of apps were free.

For paid apps:
- Median price: $2.99
- Average price: $13.96
- Maximum price: $400

The estimated gross revenue proxy was highest in FAMILY (approximately $185.78 million), followed by LIFESTYLE (approximately $57.58 million) and GAME (approximately $40.99 million).

These are rough estimates calculated using listed price multiplied by reported installs. They do not represent actual revenue.

### Sentiment Analysis

VADER was used to classify user reviews:

- Positive: 20,195 (approximately 68.0%)
- Negative: 5,867 (approximately 19.8%)
- Neutral: 3,630 (approximately 12.2%)

### Sentiment by Category

Categories with the highest positive sentiment percentages:

- COMICS: 86.67%
- AUTO_AND_VEHICLES: 82.33%
- EVENTS: 80.13%

Categories with the highest negative sentiment percentages:

- VIDEO_PLAYERS: 31.90%
- SOCIAL: 31.47%
- ENTERTAINMENT: 26.84%

## 6. Visualizations

The project includes the following visual outputs:

- `app_distribution_by_category.png`
