# IMDb Movie Review Sentiment Analysis

## Problem Statement

IMDb is one of the most popular platforms where users share their opinions and experiences about movies through written reviews. Before deciding whether to watch a movie, people often visit IMDb to understand what other viewers think about it.

However, popular movies can receive thousands of reviews, making it difficult and time-consuming for users to read through all of them to understand the overall audience opinion.

To address this problem, an automated **Movie Review Sentiment Classification System** can be developed using Natural Language Processing (NLP) and Machine Learning.

The system analyzes the textual content of movie reviews and automatically classifies each review as either **Positive** or **Negative** based on the sentiment expressed by the user.

Using text preprocessing techniques, the raw reviews are cleaned and transformed into numerical features using TF-IDF vectorization. A Naive Bayes classification algorithm is then trained to identify sentiment patterns and predict the sentiment of unseen movie reviews.

This automation helps summarize audience opinions at scale, allowing users to quickly understand whether a movie is generally receiving positive or negative feedback without manually reading thousands of reviews.