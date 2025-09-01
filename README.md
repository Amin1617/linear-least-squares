Linear Least Squares (LLS) Regression

This project contains two regression tasks using the Linear Least Squares (LLS) method. The goal is to see how well we can predict values and compare the results with scikit-learn models.

1. Tehran House Price Prediction

Predicting house prices in Tehran using features such as area, number of rooms, parking, warehouse, elevator, and location-based data.

Steps

Updated dollar prices to July 2023.

Cleaned and formatted the dataset.

Used all features for training.

Split data into training and testing with a custom train_test_split.

Trained the LLS model and compared results with LinearRegression and RidgeCV from scikit-learn.

Results
<img src="Divar_dataset/Figure_1.png" width="400"> <img src="Divar_dataset/Figure_2.png" width="400"> <img src="Divar_dataset/Figure_3.png" width="400">

Performance Metrics

Metric	LLS Model	LinearRegression	RidgeCV
MAE	2,015,576,756	2,015,418,643	1,999,349,713
MSE	2.01	2.01	1.85
RMSE	4,490,142,081	4,490,059,821	4,306,790,504
R²	0.56	0.69	0.72
2. Dollar to Rial Price Analysis

Analyzing dollar price changes during three Iranian presidencies: Ahmadinejad, Rouhani, and Raisi.

Steps

Used historical exchange rate data.

Split the dataset by presidency.

Found highest and lowest dollar prices per presidency.

Trained LLS models on each subset and compared results with scikit-learn.

Dollar Price Summary
Presidency	Highest Price	Lowest Price
Ahmadinejad	3,890	1,335
Rouhani	31,800	2,800
Raisi	55,000	20,600

Performance Metrics

Metric	LLS Model	LinearRegression
MAE	567	567
MSE	14,031,645	14,031,645
RMSE	3,745	3,745
R²	0.99	0.99
How to Run

Install requirements:

pip install -r requirements.txt


Run notebooks:

jupyter notebook house_price.ipynb   # Predict Tehran house prices
jupyter notebook dollar_rial.ipynb   # Analyze Dollar vs Rial prices

