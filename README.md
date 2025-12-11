🌦️ Predictive Weather Analytics Using Python & Data Science

A machine learning mini-project by Nandhu

📌 Project Overview

This project predicts weather temperature based on historical data using simple data science techniques.
It demonstrates:

Loading a dataset

Creating basic features from dates

Training a Random Forest model

Evaluating the model’s accuracy

This project serves as a beginner-friendly introduction to predictive analytics.
Predictive-Weather-Analytics/
│
├── src/
│   ├── data_loader.py        # loads the weather dataset
│   ├── features.py           # creates date-based features
│   └── train.py              # trains & evaluates the model
│
├── data/
│   └── weather.csv           # sample weather dataset
│
├── notebooks/                # optional - for Jupyter notebooks
├── app/                      # optional - future Streamlit app
│
├── README.md                 # project documentation
├── requirements.txt          # list of libraries used
└── .gitignore
🔧 Technologies Used

Python

pandas

scikit-learn

Random Forest Regressor

🚀 Features

✔ Loads & processes weather data
✔ Extracts simple date-based features
✔ Splits data into training and testing sets
✔ Trains a Random Forest prediction model
✔ Evaluates accuracy using MAE (Mean Absolute Error)

📊 How It Works

The dataset (weather.csv) contains dates and temperature values.

The model converts the date into numerical features like:

Month

Day

Weekday

A machine learning model (Random Forest) is trained.

The model predicts temperature for unseen days.

Accuracy is measured using MAE.

🧠 Future Improvements

Add humidity, wind speed, and rainfall as extra features

Add lag features (previous day's temperature)

Create a Streamlit app for interactive predictions

Add graphs and visualizations

Improve dataset size and accuracy

👤 Created By

Nandana H
CSBS Student
Passionate about Data Science & Cloud Technologies ☁️🔥
