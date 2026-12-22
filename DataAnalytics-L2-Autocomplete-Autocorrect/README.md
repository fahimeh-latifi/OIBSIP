# Level 2 Task 5: Autocomplete and Autocorrect Data Analytics

## Project Overview
This project analyzes and implements basic autocomplete and autocorrect systems using Natural Language Processing (NLP) techniques in Python.

The project uses the NLTK Gutenberg corpus, which contains 18 books, to build a frequency-based language model and evaluate spelling correction algorithms.

## Dataset
- **Source:** NLTK Gutenberg Corpus
- **Number of Books:** 18
- **Preprocessed Tokens:** 1,020,151
- **File:** `data/gutenberg_corpus.csv`

## Features Implemented
1. Collected and downloaded a large text corpus.
2. Applied NLP preprocessing, including tokenization, lowercasing, punctuation removal, and stopword removal.
3. Built frequency-based bigram and trigram models for autocomplete.
4. Tested autocomplete using 10 different text prefixes and displayed the top three predictions.
5. Implemented spelling correction using PySpellChecker and custom Levenshtein distance.
6. Tested both autocorrect methods on 20 misspelled words.
7. Evaluated autocomplete and autocorrect using accuracy, precision, and recall metrics.
8. Compared two spelling correction approaches.
9. Created visualizations, including the top 20 most frequent words and autocorrect confusion matrices.
10. Discussed limitations compared with production systems such as Google Keyboard.

## Results

### Autocomplete
- Total Tests: 180
- Correct Predictions in Top 3: 172
- Precision@3: 31.85%
- Recall@3: 95.56%

### Autocorrect

| Method | Correct Predictions | Accuracy |
|---|---:|---:|
| PySpellChecker | 19 / 20 | 95% |
| Levenshtein | 12 / 20 | 60% |

PySpellChecker achieved higher accuracy than the custom Levenshtein implementation on the selected test words.

## Visualizations
The project generates the following visualizations in the `outputs/` directory:
- `top_20_frequent_words.png`
- `autocorrect_confusion_matrices.png`

## Technologies
- Python
- Pandas
- NumPy
- NLTK
- PySpellChecker
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Limitations
The models use a limited vocabulary and context window. The autocorrect test set contains only 20 misspelled words. Production systems such as Google Keyboard use larger datasets, advanced language models, contextual understanding, and personalization.

## How to Run
1. Install the required packages:
   `pip install -r requirements.txt`
2. Open the notebook:
   `notebooks/autocomplete_autocorrect.ipynb`
3. Run the notebook cells in order.

## Conclusion
This project demonstrates how NLP preprocessing, n-gram language models, word frequency, and edit distance can be used to develop and evaluate basic autocomplete and autocorrect systems.