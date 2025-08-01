\# 🚗 Car Price Prediction using Machine Learning



This project aims to predict car prices based on various features such as brand, model, fuel type, mileage, and more. It uses multiple machine learning algorithms to find the best predictive model.



\## 📁 Dataset



The dataset used is `data.csv` and contains detailed information about cars, including:

\- Make

\- Model

\- Year

\- Engine Fuel Type

\- Transmission Type

\- Driven Wheels

\- Number of Doors

\- Vehicle Size and Style

\- Market Category

\- Price



\## 🧼 Data Preprocessing



\- Handled missing values:

&nbsp; - Filled numerical columns with mean

&nbsp; - Filled categorical columns with mode or 'missing'

\- Transformed price using log transformation to reduce skewness

\- Created a new feature `age` from `year`

\- Converted categorical features to lowercase and replaced spaces with `\_`

\- Applied one-hot encoding to categorical columns

\- Dropped `year` and original `price` columns after processing



\## 📊 Exploratory Data Analysis



\- Price distribution before and after log transformation

\- Visualization of missing values and value counts for categorical features



\## 🧠 Models Used



\- Linear Regression

\- K-Nearest Neighbors (KNN)

\- Support Vector Machine (SVM)

\- Decision Tree

\- Random Forest

\- XGBoost



\### Evaluation Metrics:

\- Mean Squared Error (MSE)

\- Root Mean Squared Error (RMSE)

\- R² Score



\## ✅ Best Model



The \*\*Random Forest Regressor\*\* performed best on the test set.  

It was saved for future use with the help of `joblib`.



\## 📈 Results



\- RMSE: ~ (example: 0.19)

\- R²: ~ (example: 0.88)



\## 📦 Final Model File



The model is saved as:  

```bash

car\_price\_model.pkl



