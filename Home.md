Welcome to the Evelate-Labs-Projects1-FilmFortune-A-Predictive-Study-on-Movie-Revenue-and-Viewer-Sentiment wiki!

# 🎬 Movie Success Prediction and Sentiment Study

## 🧭 Introduction

The entertainment industry constantly seeks ways to forecast a movie’s commercial viability. Traditional predictors include budget, cast, and genre—but recent developments in Natural Language Processing (NLP) and data science have introduced sentiment analysis and machine learning as tools to improve forecasting accuracy. This project integrates movie metadata with sentiment analysis on plot summaries to predict box office performance using statistical modeling.

---

## 📦 Dataset Overview

The dataset used was sourced from [Kaggle IMDB Movie Dataset](https://www.kaggle.com/), containing metadata for over 5,000 movies. The fields used for this project include:

- `movie_title`
- `genres`
- `budget`
- `gross`
- `imdb_score`
- `plot_keywords`

Additional columns were used for completeness during data cleaning.

---

## 🎯 Objective

- Predict the **gross box office revenue** of a movie using budget, sentiment, and IMDb ratings.
- Analyze **sentiment trends by genre** using VADER Sentiment Analyzer.
- Create visualizations and pivot tables to discover genre and rating-based trends.
- Deliver results via an interactive **Excel dashboard**.

---

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **Python** | Core scripting language |
| `NLTK`, `VADER` | Text sentiment analysis |
| `Pandas`, `NumPy` | Data wrangling and preprocessing |
| `Scikit-learn` | Machine learning (Linear Regression) |
| `Matplotlib`, `Seaborn` | Data visualizations |
| **Excel** | Pivot tables, dashboard export |

---

## 🧹 Data Cleaning

- Filled missing values with `median`, `mode`, or `0/Unknown` as appropriate.
- Converted relevant columns to `float` or `int` types.
- Removed rows with critical null values like `budget`, `gross`, and `plot_keywords`.

---

## 💬 Sentiment Analysis (VADER)

- Used **VADER** from the `nltk.sentiment` module to analyze plot summaries.
- Cleaned `plot_keywords` and converted them into readable phrases.
- Extracted **compound sentiment score** for each movie and stored in a new column `Sentiment_Score`.

---

## 🤖 Regression Modeling

### Features:
- `budget`
- `imdb_score`
- `Sentiment_Score`

### Target:
- `gross`

Used **Linear Regression** from `sklearn.linear_model`:

```python
model = LinearRegression()
model.fit(X_train, y_train)
Performance:

R² Score: ~0.031

RMSE: ~72 million

The model is basic but reveals directional influence of sentiment and rating on commercial outcomes.

📊 Visualizations
Sentiment Score by Genre – Bar chart sorted by average sentiment.

IMDB Score vs Average Gross – Line chart showing critical reception vs revenue.

Budget vs Gross – Scatter plot displaying correlation.

Pivot Tables – Built in Excel for genre-based and rating-based grouping.

📁 Excel Dashboard
The following sheets are included in the final Excel output:

Sheet Name	Description
Data_Predictions	Clean dataset + predicted gross
Genre_Sentiment_Pivot	Average sentiment per genre
Genre_Gross_Pivot	Mean, Sum, and Count of gross per genre
Rating_vs_Budget_Gross	IMDb score vs budget and gross
Model_Summary	R² and RMSE
Descriptive_Stats	Summary of all features

Saved as: Movie_Success_Predictions.xlsx

##  📌 **Conclusion**
This study showcases a data-driven approach to predicting movie revenue using both structured (budget, IMDb score) and unstructured (plot sentiment) features. Although the predictive accuracy is limited due to scope and data limitations, this project illustrates:
The power of sentiment as a predictor
The value of visual storytelling through Excel dashboards
The application of regression modeling in real-world entertainment analytics
