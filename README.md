# Customer Segmentation & Retail Analytics

## Overview

This repository contains two customer analytics projects built using an online retail transactional dataset:

1. **Customer Revenue Segmentation Analysis**

   * Pareto (80/20) revenue analysis
   * Dynamic monthly customer segmentation (VIP, MID, LOW)
   * Revenue concentration analysis
   * Segment-wise revenue trends over time

2. **RFM Customer Segmentation Analysis**

   * Recency, Frequency, Monetary (RFM) scoring
   * Customer value segmentation
   * Revenue contribution by RFM groups
   * Customer behavior and retention insights

## Objectives

* Understand customer purchasing behavior
* Identify high-value customers
* Analyze revenue concentration patterns
* Perform customer segmentation using multiple approaches
* Generate actionable business insights from transactional data

## Techniques Used

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Pareto Analysis
* Dynamic Customer Segmentation
* RFM Analysis
* GroupBy Aggregations
* Heatmaps & Correlation Analysis
* Data Visualization with Matplotlib and Seaborn

## Key Insights

* A small percentage of customers contribute a large share of total revenue.
* VIP customers consistently generate the majority of monthly sales.
* Customer value distribution is highly skewed toward a few high-spending customers.
* RFM analysis effectively identifies loyal, high-value, and at-risk customers.
* Revenue contribution increases significantly with higher Frequency and Monetary scores.

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure
```text
customer-segmentation-eda/
├── data/
├── notebooks/
│   ├── eda_customer_transactions.ipynb
│   └── customer_segmentation_rfm.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository
2. Create a virtual environment
3. Install dependencies using `requirements.txt`
4. Launch Jupyter Notebook
5. Run either notebook inside the `notebooks/` folder
