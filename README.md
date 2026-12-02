#CodeAlpha – Car Price Prediction (Task 3)

Project Overview

This project uses machine learning to predict the selling prices of used vehicles based on historical vehicle listing data.

The project was completed as part of the CodeAlpha Data Science Internship.

Dataset

The dataset contains 301 vehicle records and 9 columns.

It includes information such as:

- Car name
- Year of manufacture
- Selling price
- Present price
- Kilometres driven
- Fuel type
- Seller type
- Transmission type
- Number of previous owners

Target variable: "Selling_Price"

Note: Prices are expressed in the original dataset's unit of lakh, not South African rand.

Project Objectives

- Load and explore the vehicle dataset.
- Perform data cleaning and preprocessing.
- Explore relationships between vehicle features and selling prices.
- Apply feature engineering.
- Build and compare machine-learning regression models.
- Evaluate model performance using appropriate metrics.
- Generate an example vehicle price prediction.

Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

Machine Learning Models

Five regression models were trained and compared:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Random Forest Regressor
5. Gradient Boosting Regressor

Model Evaluation Results

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

Model| Test MAE| Test RMSE| R²
Random Forest| 0.616| 0.931| 0.962
Gradient Boosting| 0.815| 1.218| 0.936
Ridge Regression| 1.073| 1.578| 0.892
Lasso Regression| 1.080| 1.495| 0.903
Linear Regression| 1.102| 1.512| 0.901

Best Performing Model

Random Forest Regressor achieved the best results on the held-out test dataset.

- Test MAE: 0.616
- Test RMSE: 0.931
- Test R²: 0.962

The model achieved an R² score of approximately 96.23% on the test data.

Project Files

- "CodeAlpha_Car_Price_Prediction.ipynb" – Executed Jupyter Notebook containing the code, analysis, visualisations and model results.
- "CodeAlpha_Car_Price_Prediction_Report.pdf" – Project report containing the methodology, results and visualisations.
- "car data.csv" – Dataset used for model training and evaluation.
- "requirements.txt" – Required Python libraries.

How to Run the Project

1. Download or clone this repository.

2. Make sure all project files are in the same folder.

3. Install the required libraries:
   
   "pip install -r requirements.txt"

4. Open the notebook:
   
   "CodeAlpha_Car_Price_Prediction.ipynb"

5. Run the notebook cells to reproduce the analysis and model results.

Conclusion

This project demonstrated how machine learning regression algorithms can be used to estimate used-vehicle selling prices.

After comparing five regression models, Random Forest Regressor performed best on the test dataset.

The project provided practical experience in data analysis, preprocessing, feature engineering, model training, evaluation and prediction.

Limitations

The dataset is relatively small and historical, and includes both cars and motorcycles. The model's results are specific to this dataset and test split. They should not be interpreted as guaranteed predictions for current vehicle prices or other markets.
