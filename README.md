# Sentiment_Analysis-Python
Classifies customer reviews as Positive, Negative or Neutral using TextBlob, and visualizes negative feedback with a word cloud.

# Sentiment Analysis of Customer Reviews

A beginner-friendly NLP project that classifies product and service reviews by sentiment and highlights common words in negative feedback.

## Workflow
1. Load the review dataset (22 sentences) with pandas
2. Score each sentence using TextBlob polarity
   - `> 0` → Positive
   - `< 0` → Negative
   - `= 0` → Neutral
3. Export the labelled data to Excel
4. Filter negative reviews and generate a word cloud

## Tech Stack
Python, pandas, TextBlob, WordCloud, Matplotlib, Jupyter Notebook

## How to Run
```bash
pip install pandas textblob wordcloud matplotlib seaborn openpyxl jupyter
jupyter notebook "Sentiment Analysis.ipynb"
```
Keep `Sentiment_Analysis .csv` in the same folder as the notebook.

## Output
- `Sentiment_Analysis_Ankit.xlsx`: reviews with sentiment labels
- Word cloud of the most common words in negative reviews

## Limitations
TextBlob is lexicon-based, so some neutral reviews (e.g. "average" or "standard" service) are labelled Positive or Negative.

<img width="775" height="419" alt="Sentiment Analysis Image" src="https://github.com/user-attachments/assets/d4a959ff-b0a2-4a20-aed3-de109f52bec9" />
