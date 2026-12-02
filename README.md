#CodeAlpha Data Science Internship – Car Price Prediction

Project Overview

This project focuses on predicting the selling prices of used cars using machine learning. It explores vehicle information and applies regression models to estimate car prices based on features such as manufacturing year, kilometres driven, fuel type, seller type and transmission.

Objectives

- Explore and understand the used-car dataset.
- Clean and prepare the data for machine learning.
- Perform exploratory data analysis (EDA).
- Engineer useful features, including vehicle age.
- Train and compare different regression models.
- Evaluate model performance using appropriate regression metrics.

Dataset

The project uses a historical CarDekho used-vehicle dataset containing information about vehicle listings.

Target variable: "Selling_Price"

The dataset includes features such as:

- Car name
- Year of manufacture
- Present price
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Previous owners

Dataset source: "CarDekho Used Car Dataset" (https://github.com/RimjimRazdan/cars_price_prediction)

Note: The dataset reflects historical Indian vehicle prices, expressed in lakh rupees. It should not be interpreted as current South African market pricing.

Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Machine Learning Models

The notebook compares several regression algorithms:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor

Model performance is assessed using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Project Files

File| Description
"CodeAlpha_Car_Price_Prediction.ipynb"| Complete Python notebook and analysis
"CodeAlpha_Car_Price_Prediction_Report.pdf"| Project report
"requirements.txt"| Required Python libraries

How to Run the Project

1. Clone or download this repository.

2. Install the required libraries:
   
   pip install -r requirements.txt

3. Open the Jupyter Notebook.

4. Run the notebook cells in order.

5. Review the visualisations, model comparisons and evaluation metrics.

Conclusion

This project demonstrates how machine learning regression techniques can be used to analyse used-car data and estimate vehicle selling prices. It covers the complete workflow, from data preparation and exploratory analysis to model training and evaluation.

Project: CodeAlpha Car Price Prediction
Internship: CodeAlpha Data Science Internship
