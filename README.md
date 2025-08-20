# Weather Prediction Project

## Overview
This project analyzes and predicts local weather data using Python and machine learning techniques. The workflow includes:

- Loading and cleaning weather data from a CSV file (`local_weather.csv`).
- Selecting and renaming important weather features (precipitation, snow, snow depth, max and min temperature).
- Handling missing values and removing irrelevant columns.
- Creating new features such as rolling averages and ratios to improve prediction accuracy.
- Using Ridge regression (a regularized linear model) to predict the next day's maximum temperature based on selected features.
- Evaluating model performance using mean absolute error.
- Visualizing actual vs. predicted values to assess model accuracy.

## Technologies Used
- Python (pandas, numpy, matplotlib, scikit-learn)
- Jupyter Notebook for interactive analysis

## How It Works
1. The notebook loads weather data and preprocesses it for analysis.
2. Feature engineering is performed to create new predictors.
3. The data is split into training and testing sets.
4. A Ridge regression model is trained and used to predict future temperatures.
5. Model results are visualized and evaluated.

## Purpose
This project demonstrates how to use data science and machine learning to analyze weather data and make predictions, with a focus on feature engineering and model evaluation.
