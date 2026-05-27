# 🌧️ Australian Rainfall Prediction Classifier
## 📌 Project Overview

This project focuses on building a machine learning pipeline to predict whether it will rain in Australia based on historical weather observations.

The dataset originates from the Australian Government’s Bureau of Meteorology and contains weather measurements such as temperature, humidity, wind speed, pressure, and rainfall observations collected across multiple locations.

The project demonstrates an end-to-end machine learning workflow including:

data preprocessing

feature engineering

pipeline construction

model training

hyperparameter tuning

cross-validation

predictive evaluation

# 🎯 Project Objectives

The main objectives of this project were to:

Predict rainfall occurrence using historical weather data

Build a reusable machine learning pipeline

Apply preprocessing and feature engineering techniques

Extract seasonality-based features

Optimize model performance using Grid Search Cross-Validation

Evaluate classification performance on unseen data

# 📂 Dataset Information
## Source

Australian Government Bureau of Meteorology

## Official source:
Bureau of Meteorology Climate Data

## Dataset Features

The dataset includes weather-related variables such as:

Temperature

Humidity

Wind Speed

Pressure

Rainfall

Sunshine

Cloud Coverage

Evaporation

Wind Direction

## Target variable:

RainTomorrow (Yes/No)

# 🛠️ Technologies & Libraries Used

## Programming & Analysis

Python

Pandas

NumPy

## Machine Learning

Scikit-learn

Random Forest Classifier

GridSearchCV

Pipeline

Stratified Cross-Validation

## Visualization

Matplotlib

Seaborn

# ⚙️ Project Workflow

## 1️⃣ Data Preprocessing

Performed multiple preprocessing steps including:

Handling missing values

Encoding categorical variables

Feature scaling and transformation

Data cleaning and formatting

## 2️⃣ Feature Engineering

## 🌦️ Seasonality Feature Extraction

Created seasonality-based features from date information to capture weather pattern variations across:

Summer
Autumn
Winter
Spring

This helped improve the model’s ability to learn seasonal rainfall trends.

## 3️⃣ Machine Learning Pipeline

Built a complete machine learning pipeline combining:

preprocessing steps

feature transformation

Random Forest classifier

This ensured:

cleaner workflow

reproducibility

reduced risk of data leakage

## 🤖 Model Development

Random Forest Classifier

Used a Random Forest model for rainfall prediction due to its:

robustness

ability to handle nonlinear relationships

strong classification performance

## 🔍 Hyperparameter Tuning

Applied:

GridSearchCV

to identify the best model parameters.

The tuning process optimized:

number of estimators

tree depth

splitting criteria

minimum samples per split

## 🔄 Cross-Validation Strategy

Implemented stratified cross-validation to:

preserve target class distribution

improve evaluation reliability

reduce bias during model validation

This ensured balanced validation folds for rainfall classification.

## 📈 Model Evaluation

Evaluated the classifier using:

Accuracy

Cross-validation scores

Classification metrics

The final optimized model demonstrated strong predictive performance on unseen weather data.

## 📊 Key Learnings

Through this project, I gained hands-on experience in:

machine learning pipelines

preprocessing automation

feature engineering

seasonality extraction

hyperparameter tuning

stratified validation techniques

classification modeling

end-to-end ML workflow development

# ▶️ Future Improvements

Potential future enhancements include:

testing additional ensemble models

applying XGBoost or LightGBM

incorporating time-series forecasting methods

deploying the model as a web application

integrating real-time weather APIs

# 📬 Contact

Feel free to connect with me through GitHub or LinkedIn for collaboration, feedback, or professional discussions.
