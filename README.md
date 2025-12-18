# Car Sales Price Prediction

A machine learning project to predict car prices based on features like make, color, and odometer reading using regression models.

## Objective

To build a predictive model that estimates the selling price of used cars based on available features. This can help buyers and sellers understand fair market prices.

## Problem Statement

Many used cars are sold without a clear idea of their fair value. Estimating prices manually can be inaccurate. This project aims to automate price predictions using machine learning, providing more consistent and data-driven results.

## Tech Stack

- Python
- Pandas, NumPy (data manipulation)
- Matplotlib, Seaborn (data visualization)
- Scikit-Learn (machine learning)
- Jupyter Notebook (development environment)

## Dataset

- Contains used car listings with features:
  - `Make` (categorical)
  - `Colour` (categorical)
  - `Odometer (KM)` (numeric)
  - `Price` (target variable)

- Preprocessing:
  - Removed rows with missing `Price`
  - Imputed missing categorical values with `"missing"`
  - Imputed missing numeric values with the mean
  - One-hot encoded categorical variables

## Features

- **Categorical Features:** Make, Colour
- **Numeric Features:** Odometer (KM)

## Models Used

- Ridge Regression
- Support Vector Regression (SVR) with linear and RBF kernels
- Random Forest Regressor

## Evaluation Metrics

- **R² Score**: Measures proportion of variance explained by the model
- **Mean Absolute Error (MAE)**: Average absolute difference between predicted and actual prices
- **Mean Squared Error (MSE)**: Average squared difference, penalizing larger errors

## Results

| Model                  | R² Score |
|------------------------|----------|
| Ridge                  | 0.254    |
| SVR (Linear)           | -0.489   |
| SVR (RBF)              | 0.002    |
| Random Forest          | 0.229    |

- Ridge Regression performed the best with an R² of 0.254.
- Predictions are not very accurate yet; further improvements are needed.

## Next Steps

- Tune hyperparameters for Ridge and Random Forest models using `GridSearchCV` or `RandomizedSearchCV`.
- Try additional features (year, engine size, fuel type) for better predictions.
- Experiment with more advanced models like XGBoost or Gradient Boosting Regressors.
