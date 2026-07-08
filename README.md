# ⚽ English Premier League Match Outcome Prediction

## Overview

This project builds an end-to-end machine learning pipeline to predict English Premier League (EPL) match outcomes using historical match data and team performance statistics.

The model predicts one of three possible outcomes:

* 🏠 Home Win (H)
* 🤝 Draw (D)
* 🚗 Away Win (A)

The project focuses on feature engineering, preventing data leakage, and building a strong baseline model using Multinomial Logistic Regression.

---

## Dataset

* **Source:** https://www.football-data.co.uk/
* **Competition:** English Premier League (EPL)
* **Seasons Used:**

  * 2019–20
  * 2020–21
  * 2021–22
  * 2022–23
  * 2023–24
  * 2024-25
  * 2025-26

The dataset includes information such as:

* Home Team
* Away Team
* Full-Time Goals
* Match Result
* Shots
* Shots on Target

---

## Project Workflow

1. Load and combine multiple EPL seasons.
2. Clean and preprocess the data.
3. Convert match data into a team-level dataset.
4. Engineer rolling statistics using each team's previous five matches.
5. Prevent data leakage using shifted rolling averages.
6. Merge home and away team statistics back into the original match dataset.
7. Split the data chronologically into training and testing sets.
8. Standardize features using `StandardScaler`.
9. Train a Multinomial Logistic Regression model.
10. Evaluate model performance.

---

## Features Used

### Home Team

* Rolling Average Goals Scored
* Rolling Average Goals Conceded
* Rolling Average Shots
* Rolling Average Shots on Target
* Rolling Average Points

### Away Team

* Rolling Average Goals Scored
* Rolling Average Goals Conceded
* Rolling Average Shots
* Rolling Average Shots on Target
* Rolling Average Points

All rolling features are calculated using the **previous five matches only**, ensuring no future information is used during prediction.

---

## Machine Learning Model

* Multinomial Logistic Regression
* StandardScaler for feature normalization
* Chronological train/test split to simulate real-world predictions

---

## Results

**Test Accuracy:** **51.64%**

Classification Report Highlights:

* Strongest performance on Home Wins
* Reasonable performance on Away Wins
* Poor performance on Draws, highlighting the challenge of predicting evenly matched games using only recent-form statistics

This model serves as a strong baseline for future improvements.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

---

## Future Improvements

Potential enhancements include:

* Home and Away form separately
* Goal Difference rolling averages
* League position features
* Head-to-head statistics
* Days of rest between matches
* Expected Goals (xG)
* Random Forest
* XGBoost
* LightGBM

---

## Repository Structure

```text
├── epl_match_prediction.ipynb
├── README.md
├── requirements.txt
└── data/
    ├── E0_1920.csv
    ├── E0_2021.csv
    ├── E0_2122.csv
    ├── E0_2223.csv
    ├── E0_2324.csv
    ├── E0_2425.csv
    └── E0_2526.csv
```

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Data preprocessing
* Feature engineering
* Rolling window calculations
* Preventing data leakage
* Time-aware train/test splitting
* Training and evaluating multiclass classification models
* Building an end-to-end machine learning pipeline using real-world sports data
