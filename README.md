House Price Prediction

This project focuses on building a machine learning model to predict house prices based on various features such as location, income, population, and housing characteristics.

The goal of this project was to understand how a complete machine learning workflow is implemented in practice, starting from data preprocessing to model evaluation and prediction.

Project Overview

The model takes multiple input features, including:

Longitude and latitude
Housing median age
Total number of rooms and bedrooms
Population and number of households
Median income
Ocean proximity

Using these features, the model predicts the median house value.

Approach

The project follows a structured machine learning pipeline:

Data cleaning and preprocessing
Handling missing values
Feature engineering
Building a pipeline using Scikit-learn
Training a regression model using HistGradientBoostingRegressor
Hyperparameter tuning with GridSearchCV
Model evaluation using RMSE and residual analysis
Model Evaluation

The model performance was evaluated using:

Root Mean Squared Error (RMSE)
Residual plots to analyze prediction errors

These steps helped in understanding how well the model generalizes to unseen data.

Example Usage
example_pred = predict_house_price(
    model=hgb_best,
    longitude=-122.230,
    latitude=37.880,
    housing_median_age=41,
    total_rooms=880,
    total_bedrooms=129,
    population=322,
    households=126,
    median_income=8.3252,
    ocean_proximity="NEAR BAY"
)

print(example_pred)
Technologies Used
Python
NumPy and Pandas
Matplotlib and Seaborn
Scikit-learn
Project Structure
house-price-prediction/
│── house_price_prediction.ipynb
│── housing.csv
│── .gitignore
│── README.md
Learning Outcomes

Through this project, I learned:

How to build an end-to-end machine learning pipeline
The importance of data preprocessing and feature engineering
How to tune models using GridSearchCV
How to evaluate regression models effectively
How to structure a machine learning project
Future Improvements
Deploy the model using FastAPI or Streamlit
Experiment with advanced models like XGBoost or LightGBM
Improve feature engineering for better accuracy
