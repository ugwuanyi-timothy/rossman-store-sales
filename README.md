# Rossmann Store Sales Prediction



An end-to-end machine learning project focused on forecasting daily sales across Rossmann drug stores using historical sales data, store information, promotions, and time-based features.

### Project Overview

Accurate sales forecasting helps retailers make better decisions about inventory management, staffing, and business planning.

In this project, I developed machine learning models to predict daily sales for Rossmann stores. I explored the dataset, performed feature engineering, trained and evaluated xgboost model, and used model interpretation techniques to understand the factors influencing sales.

### Personal Motivation

My interest in this project is partly inspired by my own business experience. I owned and operated a retail store for three years before insecurity in the region where I operated forced me to discontinue the business.

That experience gave me firsthand insight into the challenges of retail operations, including changing customer demand, sales fluctuations, promotions, and the importance of making informed business decisions.

It also motivated me to explore how machine learning can be applied to practical business problems, particularly sales forecasting and planning.

### Project Objectives

* Explore sales patterns across stores and over time.
* Understand the influence of promotions, holidays, and store characteristics on sales.
* Engineer meaningful features to improve prediction accuracy.
* Train machine learning model.
* Evaluate model performance using Root Mean Square Percentage Error (RMSPE).
* Interpret model predictions using feature importance and SHAP.

### Methodology

The project followed these main stages:

1. Exploratory Data Analysis: Examined sales distributions, customer patterns, promotions, store types, and trends over time.
2. Data Preparation: Handled missing values, prepared datasets, and processed relevant features.
3. Feature Engineering: Created time-based, lag, rolling, and promotion-related features to capture sales patterns.
4. Model Development: Experimented with gradient boosting models and evaluated their performance.
5. Model Evaluation: Compared predictions using RMSPE and Kaggle leaderboard results.
6. Model Interpretation: Used feature importance and SHAP analysis to understand the contribution of different features.

### Model Performance

The project achieved the following results:

|Evaluation|RMSPE|
|-|-|
|Local validation|0.11232|
|Kaggle Public|Leaderboard 0.10549|
|Kaggle Private|Leaderboard 0.11204|

The close local validation and private leaderboard scores suggest that the model maintained consistent performance on unseen data.

### Key Findings

* Promotions have a strong influence on daily sales.
* Historical sales and lag features provide useful information for forecasting.
* Store characteristics and customer activity contribute to differences in sales across stores.
* Feature importance and SHAP analysis helped explain the model's predictions.

### Project Visualizations

The images folder contains selected visualizations from the project, including exploratory data analysis, feature importance, SHAP analysis, and Kaggle leaderboard results.

### Project Structure

```text

rossmann-store-sales/
│
├── Notebook/
│ └── rossman-store-sales.ipynb
│
├── Images/
│ ├── rossmann_eda_dashboard.png
│ ├── feature_importance.png
│ ├── shap_summary.png
│ └── kaggle-result.png
│
└── README.md

```

### Technologies Used

* Python
* Pandas and NumPy
* Matplotlib and Seaborn
* Scikit-learn
* XGBoost
* SHAP
* Jupyter Notebook

### How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the Rossmann Store Sales dataset from Kaggle.
4. Place the dataset in the appropriate location expected by the notebook.
5. Open and run the notebook using Jupyter Notebook.

### Conclusion

This project gave me the opportunity to combine practical business understanding with machine learning. Beyond developing a sales forecasting model, I gained experience in data exploration, feature engineering, model evaluation, and interpretation. The results demonstrate how historical sales patterns, promotions, and store-related information can be used to build useful retail sales forecasts.

## Author: Ugwuanyi Timothy

