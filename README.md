# Novexa Technologies – Task 15: Data Analysis Capstone

## Project Overview

This project applies a complete data analysis workflow to a real-world customer churn dataset. The analysis focuses on understanding customer churn patterns, identifying key factors associated with churn, and generating actionable business recommendations.

## Business Problem

Customer churn can negatively impact business revenue and customer retention. The objective of this project is to analyze customer data, identify churn patterns, understand customer behavior, and provide data-driven recommendations to improve customer retention.

## Objectives

* Clean and preprocess the dataset
* Analyze customer churn patterns
* Perform Exploratory Data Analysis (EDA)
* Identify important churn-related factors
* Create meaningful visualizations
* Generate business insights
* Provide actionable recommendations

## Dataset

The project uses a real-world customer churn dataset.

The dataset is included in:

```text
dataset/dataset.csv
```

## Key Results

* **Overall Churn Rate:** 26.5%
* **Month-to-Month Customer Churn:** 42.7%
* **Average Monthly Charges of Churned Customers:** $74.44

These metrics are derived from the executed analysis.

## Analysis Performed

The notebook covers:

* Data loading and inspection
* Missing-value analysis
* Duplicate detection and handling
* Data cleaning and preprocessing
* Descriptive statistics
* Exploratory Data Analysis
* Customer churn analysis
* Category and segment comparisons
* Correlation analysis
* Visualization and trend analysis
* Business insights and recommendations

## Visualizations

The analysis includes more than 10 visualizations using Matplotlib and Seaborn to identify important customer churn patterns and relationships.

## Project Structure

```text
Novexa-Task-15-Data-Analysis-Capstone/
│
├── README.md
├── requirements.txt
│
├── dataset/
│   └── dataset.csv
│
├── analysis/
│   └── data_analysis_capstone.ipynb
│
├── report/
│   └── Data_Analysis_Report.pdf
│
└── presentation/
    └── Data_Analysis_Presentation.pdf
```

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

Then open:

```text
analysis/data_analysis_capstone.ipynb
```

## Business Insights

The analysis highlights significant churn among month-to-month customers and shows that churned customers have relatively high average monthly charges. These findings can help identify customers who may require targeted retention strategies.

## Recommendations

* Focus retention efforts on month-to-month customers.
* Identify high-value customers showing churn risk.
* Develop targeted retention offers and engagement strategies.
* Monitor customer behavior and churn indicators regularly.
* Use data-driven customer segmentation for retention campaigns.

## Deliverables

* Executed Jupyter Notebook
* Cleaned/processed dataset
* Data Analysis Report
* Data Analysis Presentation
* README documentation
