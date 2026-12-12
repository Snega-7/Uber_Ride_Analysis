\# Uber Ride Analysis



\## Project Overview

This project analyzes Uber ride data using Python and Data Science techniques to understand ride demand, fare patterns, and customer travel behaviour.



\## Objectives

\- Analyze ride demand by hour, day, and month.

\- Identify peak ride hours and busiest days.

\- Study fare revenue trends.

\- Analyze passenger count patterns.

\- Build a basic fare prediction model.



\## Technologies Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Scikit-learn

\- Jupyter Notebook



\## Dataset

The project uses an Uber ride dataset containing 199,257 valid records after preprocessing.



Key columns include:

\- Fare Amount

\- Pickup Date and Time

\- Pickup Latitude and Longitude

\- Dropoff Latitude and Longitude

\- Passenger Count



\## Data Preprocessing

\- Checked missing values.

\- Removed invalid records using fare, passenger count, and coordinate conditions.

\- Converted pickup date and time into datetime format.

\- Extracted hour, day, month, and day of the week.

\- Checked duplicate records.



\## Exploratory Data Analysis

The analysis includes:

\- Hourly ride demand.

\- Daily ride demand.

\- Monthly ride demand.

\- Passenger count distribution.

\- Hourly fare revenue.

\- Average fare by hour.

\- Daily and monthly fare revenue.



\## Machine Learning

A Linear Regression model was implemented to predict fare amounts using hour, day, month, and passenger count.



The model was evaluated using:

\- Mean Absolute Error (MAE)

\- R² Score



The model achieved a low R² score, indicating that further feature engineering and model improvement are required.



\## Key Insights

\- Total valid rides: 199,257.

\- Average fare: 11.37.

\- Peak ride hour: 7 PM.

\- Busiest day: Friday.

\- Busiest month: May.

\- Highest revenue hour: 7 PM.

\- Most common passenger count: 1.



\## Project Structure

```text

Uber\_Ride\_Analysis/

│

├── data/

│   └── uber.csv

│

├── notebooks/

│   └── Uber\_Ride\_Analysis.ipynb

│

└── README.md

```



\## Conclusion

This project demonstrates how Python, data analysis, visualization, and machine learning can be used to understand Uber ride patterns and generate useful business insights.

