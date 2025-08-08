# Tweet-Sentiment-Analysis
📌 Overview
This project performs sentiment analysis using NLTK’s VADER (Valence Aware Dictionary and sEntiment Reasoner).
The workflow:

Load dataset from a public GitHub source (≈ 24k tweets).

Preprocess tweets — remove URLs, punctuation, stopwords, numbers, and apply stemming.

Compute sentiment scores — Positive, Negative, Neutral using VADER.

Aggregate results to determine overall dataset sentiment.

Visualize the sentiment distribution in a bar chart.

📂 Dataset
Source: Twitter Hate Speech & Offensive Language Dataset

Size: 24,783 tweets

Columns used: tweet

🛠 Preprocessing Steps
Convert to lowercase

Remove text in square brackets [ ]

Remove URLs and HTML tags

Remove punctuation and numbers

Remove stopwords (NLTK English list)

Apply Snowball stemming

Scores:

Positive → proportion of positive sentiment in the tweet

Negative → proportion of negative sentiment in the tweet

Neutral → proportion of neutral sentiment in the tweet

📈 Results
Overall sentiment: Neutral 🙂

Aggregate scores:

Positive: ≈ 2,338

Negative: ≈ 5,686

Neutral: ≈ 16,759

📌 Interpretation:
Most tweets are neutral, but among non-neutral tweets, negative sentiment dominates over positive sentiment.
