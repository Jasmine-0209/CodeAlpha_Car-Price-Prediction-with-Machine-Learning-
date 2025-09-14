project Overview:

This project focuses on predicting the selling price of used cars based on various features such as their current price, year of manufacture, and distance driven. The analysis is conducted using a Jupyter notebook that outlines the entire process from data preprocessing to model training and evaluation.

Files:

car_Analysis.ipynb: This is the core Jupyter notebook that contains the Python code for the car price prediction analysis.


car.dataset.csv: This CSV file contains the dataset used for the project. It includes columns like 

Car_Name, Year, Selling_Price, Present_Price, Driven_kms, Fuel_Type, Selling_type, Transmission, and Owner.


Car.MP4.mp4: A video file that provides a visual walkthrough and explanation of the project.

Analysis Workflow
The car_Analysis.ipynb notebook follows a structured workflow for predicting car prices:


Data Loading: The notebook prompts the user to upload the car.dataset.csv file, which is then loaded into a pandas DataFrame.


Data Cleaning: The code handles missing values and removes duplicate rows to ensure data quality.


Feature and Target Definition: The Selling_Price column is automatically set as the target variable for prediction.


Preprocessing: The data is preprocessed, which includes scaling numeric features using StandardScaler and one-hot encoding categorical features using OneHotEncoder.


Model Training: The preprocessed data is split into training and testing sets. Two machine learning models, 

Linear Regression and Random Forest Regressor, are trained to predict the car prices.


Model Evaluation: The performance of each model is evaluated using metrics such as Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the R-squared score (R²). The notebook also visualizes the predicted prices against the actual prices.

How to Run:

To run this project, follow these steps:

1.Open the car_Analysis.ipynb notebook in a Jupyter environment like Google Colab.

2.Follow the on-screen prompts to upload the car.dataset.csv file.

3.Run all the cells in the notebook sequentially to perform the complete analysis.

Demo Video:

https://github.com/user-attachments/assets/e0ce909f-66e9-42f7-8458-86dbea7d4828

