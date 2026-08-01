# Used Car Price Prediction Project

This project builds a supervised regression model to predict used-car listing prices and translate those predictions into practical pricing decisions.

## Project Goal

The goal is to estimate a fair market price for a used car based on listing information such as mileage, model year, accident history, engine details, brand, model, fuel type, and transmission.

The project is designed for three main stakeholders:

- Buyers who want to identify overpriced or bargain listings
- Sellers who want realistic prices that reduce time on market
- Platforms that need transparent and defensible valuation logic

## Dataset

The project uses `used_cars.csv`, a used-car listings dataset from Kaggle:

https://www.kaggle.com/datasets/taeefnajib/used-car-price-prediction-dataset

## Methods

The notebook performs an end-to-end modeling workflow:

1. Clean price and mileage fields into numeric values
2. Create useful features such as car age, engine liters, engine cylinders, and accident-missing indicators
3. Group rare brands and models to reduce sparse category problems
4. Transform the target with `log1p(price)` to handle extreme right-skew
5. Compare a mean-price baseline, Linear Regression, and Random Forest
6. Validate results with a stratified train/test split and 5-fold cross-validation
7. Analyze error by price band, brand, accident history, and car age
8. Convert predicted prices into decision bands: Bargain, Fair, or Overpriced

## Model Results

The final model satisfies the project success criterion.

- Mean Predictor MAE: `$32,789.82`
- Best Tuned Random Forest MAE: `$15,427.96`
- MAE improvement: about `53%`
- Mean Predictor RMSE: `$127,652.38`
- Best Tuned Random Forest RMSE: `$115,785.46`

The original success target was at least a `15%` lower holdout MAE than the mean-price baseline without making RMSE worse. The Random Forest model exceeded that target.

## Business Decision Layer

After predicting a fair market price, the project compares the listed price to the predicted price:

- `Bargain`: listed price is at least 10% below predicted fair value
- `Fair`: listed price is within 10% of predicted fair value
- `Overpriced`: listed price is at least 10% above predicted fair value

This makes the model output easier to use for real pricing decisions instead of only reporting a raw prediction.

## Key Findings

- Mileage is one of the strongest predictors of used-car price.
- Engine cylinders, model year, and car age also provide important pricing signal.
- Random Forest performs better than Linear Regression because pricing patterns are nonlinear.
- The model is strongest for mainstream used cars and less reliable for very expensive, very old, accident-damaged, or unusual-brand vehicles.
- Segment-level error analysis is important because global metrics can hide high-risk cases.

## Files

- `used_car_project.ipynb`: main analysis and modeling notebook
- `used_cars.csv`: dataset used for training and evaluation
- `.gitignore`: excludes local environment and cache files

## How to Run

Open `used_car_project.ipynb` in Jupyter Notebook or VS Code and run the cells from top to bottom.

The notebook expects `used_cars.csv` to be in the same folder.
