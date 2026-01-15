# ICU Length of Stay Prediction using Machine Learning

This repository contains the Google Colab notebooks and supporting materials
developed as part of an MSc dissertation in Big Data and Data Science.

## Project Overview
The project investigates whether early ICU data (first 24 hours)
can be used to predict intensive care unit (ICU) length of stay (LOS)
and prolonged ICU admission (≥7 days) using machine learning methods.

## Data Source
The analysis is based on the eICU Collaborative Research Database.
Due to data governance and ethical restrictions, raw patient-level data
is not included in this repository.

## Methods Used
- Exploratory Data Analysis (EDA)
- Linear Regression (log-transformed LOS)
- Logistic Regression for long-stay classification
- Random Forest and XGBoost models
- Model calibration analysis
- SHAP-based interpretability

## Key Considerations
- Strict attention was paid to data leakage and evaluation bias
- Group-aware validation was used for multi-centre data
- Results were critically analysed rather than selectively reported

## Tools and Libraries
- Python
- Google Colab
- pandas, numpy, scikit-learn
- xgboost
- shap
- matplotlib, seaborn

## Ethical Statement
All analyses were conducted on anonymised critical care data
in accordance with the eICU database usage agreement and
ethical guidelines for responsible machine learning research.

## Author
Ranjitha Natesan  
MSc Big Data and Data Science
