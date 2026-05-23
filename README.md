# Google Play Store Apps Analysis

## Project Overview
This project performs exploratory data analysis (EDA) on the Google Play Store dataset to uncover insights about mobile applications, app categories, ratings, pricing strategies, installs, and user sentiment.

The analysis is based on two datasets:

- `apps.csv` → Contains app details from the Google Play Store
- `user_reviews.csv` → Contains user reviews and sentiment analysis data

The project demonstrates data cleaning, preprocessing, visualization, and sentiment analysis using Python data science libraries.

---

## Objectives

The main goals of this project are:

- Clean and preprocess raw app market data
- Analyze app categories and market share
- Explore app ratings distribution
- Study relationships between:
  - App size and ratings
  - App price and ratings
  - Free vs paid app popularity
- Detect and filter junk apps
- Perform sentiment analysis on user reviews

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

---

## Dataset Information

### apps.csv
Contains:
- App name
- Category
- Rating
- Reviews
- Size
- Installs
- Type
- Price
- Content Rating
- Genres
- Last Updated
- Current Version
- Android Version

### user_reviews.csv
Contains:
- App
- Review
- Sentiment
- Sentiment Polarity
- Sentiment Subjectivity

---

## Project Workflow

### 1. Data Cleaning
- Removed duplicate records
- Removed special characters (`+`, `,`, `$`)
- Converted columns to numeric data types

### 2. Exploratory Data Analysis
- Category distribution
- App ratings distribution
- App size vs rating
- App price vs rating
- Free vs paid installs comparison

### 3. Visualization
Used:
- Plotly interactive charts
- Seaborn statistical plots
- Matplotlib visualizations

### 4. Sentiment Analysis
- Merged review dataset with app dataset
- Compared sentiment polarity between free and paid apps

---

## Key Insights

- Family and Game apps dominate the Play Store
- Most apps have ratings above 4.0
- Highly rated apps are generally between 2 MB and 20 MB
- Most apps are priced below $10
- Paid apps tend to receive slightly more positive reviews
- Free apps experience more extreme negative feedback

