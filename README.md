# 🚕 Uber Ride Analysis

### Exploratory Data Analysis & Fare Prediction Using Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

---

## 📌 Project Overview

Uber Ride Analysis is a Data Science project that explores ride demand, fare patterns, passenger behaviour, and revenue trends using Python.

The project applies **data preprocessing, Exploratory Data Analysis (EDA), data visualization, and Linear Regression** to understand ride patterns and build a basic fare prediction model.

## 🎯 Objectives

- Analyze ride demand by hour, day, and month.
- Identify peak ride hours and busiest days.
- Study fare revenue trends.
- Analyze passenger count patterns.
- Build a basic fare prediction model.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Development and analysis |

## 📂 Dataset

The project uses an Uber ride dataset containing **199,257 valid records after preprocessing**.

Key columns include:

- Fare Amount
- Pickup Date and Time
- Pickup Latitude and Longitude
- Dropoff Latitude and Longitude
- Passenger Count

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Checked missing values.
- Removed invalid records using fare, passenger count, and coordinate conditions.
- Converted pickup date and time into datetime format.
- Extracted hour, day, month, and day of the week.
- Checked duplicate records.

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to identify ride patterns and understand fare trends.

The analysis includes:

- Hourly ride demand.
- Daily ride demand.
- Monthly ride demand.
- Passenger count distribution.
- Hourly fare revenue.
- Average fare by hour.
- Daily and monthly fare revenue.

## 🤖 Machine Learning – Fare Prediction

A **Linear Regression** model was implemented to predict fare amounts.

The model uses the following input features:

- Hour
- Day
- Month
- Passenger Count

### Model Evaluation

The model was evaluated using:

- **Mean Absolute Error (MAE):** Measures the average prediction error.
- **R² Score:** Measures how well the model explains variations in fare amounts.

The model achieved a low R² score, indicating that further feature engineering and model improvement are required.

## 💡 Key Insights

The analysis produced the following findings:

| Metric | Result |
|---|---:|
| Total Valid Rides | 199,257 |
| Average Fare | 11.37 |
| Peak Ride Hour | 7 PM |
| Busiest Day | Friday |
| Busiest Month | May |
| Highest Revenue Hour | 7 PM |
| Most Common Passenger Count | 1 |

### Key Observations

- Ride demand reaches its peak at **7 PM**.
- Friday is the busiest day.
- May records the highest number of rides.
- The highest fare revenue is observed at 7 PM.
- Most rides have one passenger.

## 📈 Visualizations

The project uses visualizations to understand ride demand, passenger patterns, and fare trends.

The analysis includes:

- Hourly ride demand charts.
- Daily and monthly ride analysis.
- Passenger count distribution.
- Hourly fare revenue visualization.
- Average fare analysis.
- Daily and monthly revenue trends.

## 📁 Project Structure

```text
Uber_Ride_Analysis/
│
├── data/
│   └── uber.csv
│
├── notebooks/
│   └── Uber_Ride_Analysis.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Improve fare prediction accuracy through feature engineering.
- Explore additional machine learning algorithms.
- Include more relevant features in the prediction model.
- Develop an interactive dashboard for ride analysis.
- Perform deeper analysis of geographical ride patterns.

## 📝 Conclusion

This project demonstrates how Python, data analysis, visualization, and machine learning can be used to understand Uber ride patterns and generate useful business insights.

Through Exploratory Data Analysis and Linear Regression, the project identifies ride demand trends, peak hours, fare patterns, and passenger behaviour. It also provides a foundation for improving fare prediction models in future work.

---

**Developed using Python and Data Science techniques.**
