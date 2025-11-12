# ML-Mini-Projects

This repository contains a collection of mini machine learning projects.

## Project 1: Hydrogen Price Index Prediction

This project focuses on predicting the Hydrogen Price Index (HPI) using various machine learning models. The goal is to build a model that can accurately forecast the HPI based on a set of related features.

### Project Overview

The project is implemented in a Jupyter Notebook (`hydrogin_price_index/ML_proj_final.ipynb`). The notebook covers the entire machine learning workflow, from data loading and cleaning to model training, evaluation, and tuning.

### Dataset

The primary dataset used in this project is `hpi_table.xlsx`. It contains time-series data with various features related to the hydrogen market, including:

-   Spot market prices
-   Market values for different types of wind and solar energy
-   CAPEX and OPEX for PEM and ALK electrolyzers
-   Storage costs
-   Carbon tax
-   Demand from different sectors
-   Natural gas prices
-   Prices of grey and blue hydrogen

### Methodology

1.  **Data Loading and Preprocessing:**
    -   The data is loaded from the Excel file into a pandas DataFrame.
    -   The 'date' column is set as the index.
    -   Missing values are handled using linear interpolation.

2.  **Feature Engineering:**
    -   New features are created from the date index, such as `month` and `year`.
    -   A lagged feature for the index (`index_lag_1`) is created to capture temporal dependencies.

3.  **Model Training and Evaluation:**
    -   The data is split into training and testing sets based on a time-series approach.
    -   Three different regression models are trained and evaluated:
        -   Linear Regression
        -   Random Forest Regressor
        -   XGBoost Regressor
    -   The models are evaluated using the Mean Absolute Error (MAE) metric.

4.  **Hyperparameter Tuning:**
    -   `GridSearchCV` with `TimeSeriesSplit` is used to find the optimal hyperparameters for the Random Forest and XGBoost models. This ensures that the time-series nature of the data is respected during cross-validation.

5.  **Results and Visualization:**
    -   The notebook includes visualizations of the data, such as the Hydrogen Price Index over time.
    -   It also provides a plot comparing the actual HPI values with the predictions from the best-performing model on the test set.

### How to Run the Project

1.  Make sure you have Python and Jupyter Notebook installed.
2.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib openpyxl scikit-learn xgboost
    ```
3.  Open and run the `hydrogin_price_index/ML_proj_final.ipynb` notebook.

### Files in this Project

-   `ML_proj_final.ipynb`: The main Jupyter Notebook with the complete code and analysis.
-   `hpi_table.xlsx`: The dataset used for the project.
-   `hpi_data_final_clean_90rows.xlsx`: A cleaned version of the data exported from the notebook.
-   `data_split_visualization.png`: A plot showing how the data was split into training and testing sets.