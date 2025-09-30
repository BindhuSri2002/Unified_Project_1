# Unified_Project_1


# Project Description

This project analyzes a dataset of NASA climate-related social media/text data to understand user engagement, common discussion topics, and sentiment trends.

# Libraries Used

pandas: for handling and cleaning tabular data.

matplotlib & seaborn: for creating visualizations like bar charts, histograms, and time series plots.

wordcloud: to generate a visual representation of the most frequent words.

nltk (Natural Language Toolkit): for natural language processing, specifically sentiment analysis.

# Data Loading and Preprocessing

The dataset (climate_nasa.csv) is loaded into a DataFrame.

The date column is converted into proper datetime format.

Missing values are checked, and missing text entries are replaced with empty strings.

# Engagement Analysis

A new metric called engagement is created by adding likes and comments.

The top profiles with the highest total engagement are identified.

A bar chart shows which profiles have the most influence.

# Text Analysis (Word Cloud)

All text entries are combined into one corpus.

A word cloud is generated, highlighting the most frequently used words in the dataset.

This helps in spotting common themes and keywords in climate discussions.

# Sentiment Analysis

Sentiment scores are calculated using VADER (Valence Aware Dictionary and sEntiment Reasoner).

Each post is assigned a sentiment score (positive, negative, or neutral).

A histogram shows the overall distribution of sentiment across all posts.

# Profile-Level Sentiment

Average sentiment is calculated for each profile.

The top profiles with the most positive sentiment are displayed.

A bar chart highlights these results.

# Time-Series Sentiment Trend

Sentiment scores are averaged by month.

A time-series plot shows how the sentiment of climate-related discussions has changed over time.
