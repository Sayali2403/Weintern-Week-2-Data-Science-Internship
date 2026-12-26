# Weintern-Week-2-Data-Science-Internship

# Sales Analysis and Prediction

**Author:** Sayali Sawant
**Organization:** WeIntern Pvt. Ltd.
**Environment:** Python, Google Colab

## Project Overview

This project focuses on analyzing historical retail sales data and developing machine learning models to predict daily sales across Rossmann stores.

## Tasks and Objectives

### Task 1: Data Cleaning

**Objective:**

- Inspect and understand the sales and store datasets.
- Identify and handle missing values, unusual values and data inconsistencies.
- Prepare and save cleaned datasets for further analysis.

### Task 2: Exploratory Data Analysis (EDA)

**Objective:**

- Analyze sales performance across different store types and promotional periods.
- Identify weekly and monthly sales patterns.
- Explore relationships between customers, sales and other relevant variables through visualizations.

### Task 3: Sales Prediction Model

**Objective:**

- Perform feature engineering and prepare data for machine learning.
- Develop and evaluate Linear Regression and Random Forest models.
- Apply RandomizedSearchCV for hyperparameter tuning and compare model performance.

## Dataset

The project uses the Rossmann Store Sales dataset from Kaggle.

**Dataset:** [Rossmann Store Sales – Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales/data)

The dataset contains historical sales records and store-related information.

## Project Structure



```text
Sales-Analysis-and-Prediction/
│
├── Data/
│   ├── raw/
│   │   ├── sales.zip
│   │   └── store.zip
│   │
│   └── cleaned/
│       ├── sales_cleaned.zip
│       └── store_cleaned.csv
│
├── Notebooks/
│   ├── Week 2 -1.Data Cleaning.ipynb
│   ├── Week 2 -2.Exploratory Data Analysis.ipynb
│   └── Week 2 -3.Sales Prediction Model.ipynb
│
├── Outputs/
│   └── Visualization images and analytical outputs
│
├── Report/
│   ├── Week 2 Report.pdf
│   └── Week 2 Presentation.pptx
│
├── requirements.txt
└── README.md
```

## How to Run the Project

The project was developed and executed using **Google Colab**.

1. Clone or download this GitHub repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the required notebook from the `Notebooks` folder.
4. Extract the required ZIP files from the `Data` folder.
5. Upload the corresponding CSV datasets to the Colab environment.

**Recommended execution order:**

1. Task 1 – Week_2_1_Data_Cleaning.ipynb
2. Task 2 – Week_2_2_Exploratory_Data_Analysis.ipynb
3. Task 3 – Week_2_3_Sales_Prediction_Model.ipynb

For Tasks 2 and 3, use the cleaned datasets generated in Task 1.

- **Task 1 – Data Cleaning:** Start with the raw `sales.csv`(`train.csv` in original dataset) and `store.csv` datasets. Run the notebook sequentially to generate the cleaned datasets.
- **Task 2 – Exploratory Data Analysis:** Use `sales_cleaned.csv` and `store_cleaned.csv` generated in Task 1. Execute the notebook to reproduce the analysis and visualizations.
- **Task 3 – Sales Prediction Model:** Load the cleaned datasets and execute the notebook sequentially to perform feature engineering, model training, evaluation and hyperparameter tuning.

**Important:** If the uploaded CSV files are not placed directly in `/content/`, update the file paths in the dataset-loading cells accordingly.

Run all notebook cells in order to reproduce the results.

## Required Libraries

The project uses the following Python libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install the dependencies using:

```bash
pip install -r Week 2-requirements.txt
```

The notebooks can also be executed using Google Colab, which provides most of these libraries by default.

## Submission

This repository contains the datasets, three task-specific Jupyter notebooks, visualization outputs, final project report and presentation prepared for the WeIntern Week 2 Data Analytics Internship assignment.
