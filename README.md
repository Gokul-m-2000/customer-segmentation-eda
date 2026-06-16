# Customer Segmentation & Revenue Concentration Analysis

## Overview
This project analyzes customer purchasing behavior to identify revenue
concentration and perform dynamic monthly customer segmentation.

The analysis applies cumulative (Pareto) techniques to classify customers
into VIP, MID, and LOW segments based on their contribution to monthly revenue.

## Objectives
- Analyze customer revenue distribution
- Identify revenue concentration using cumulative analysis
- Perform dynamic monthly customer segmentation
- Visualize segment-level revenue contribution over time

## Dataset
The project uses an online retail transactional dataset containing
customer purchases, quantities, and prices.

## Key Techniques
- Pandas groupby and aggregation
- Cumulative revenue (Pareto) analysis
- Dynamic customer segmentation
- Time-based analysis (monthly aggregation)
- Data visualization using Matplotlib and Seaborn

## Key Insights
- Revenue is highly concentrated among a small fraction of customers
- VIP customers consistently contribute the majority of monthly revenue
- Segment-level revenue shares remain stable over time, indicating persistent
  revenue concentration
- Dynamic segmentation ensures accurate customer classification as behavior evolves

## Project Structure

```text
customer-segmentation-eda/
├── data/
├── notebooks/
├── README.md
├── requirements.txt
```text


## How to Run
1. Clone the repository
2. Create a virtual environment
3. Install dependencies using `requirements.txt`
4. Run the notebook in Jupyter
