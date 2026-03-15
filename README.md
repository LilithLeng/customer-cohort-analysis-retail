# Customer Retention & Segmentation Analysis for a Bike Retailer

This project analyzes transaction data from a bikes and cycling accessories retailer to understand customer behavior, retention patterns, and purchasing value.

Two major analytical approaches are used in this project:

- **Cohort Analysis** to measure customer retention over time  
- **RFM Segmentation** to identify high-value customer groups  

The analysis helps businesses understand how customers behave after their first purchase and which customers contribute the most value to the business.

---

# Project Overview

Customer retention and customer value are two critical factors that determine long-term business success. While acquiring new customers is important, retaining existing customers and understanding their purchasing patterns can significantly improve profitability.

This project combines **cohort analysis** and **RFM segmentation** to provide a comprehensive view of customer behavior.

The analysis focuses on:

- Tracking customer retention over time  
- Measuring repeat purchasing behavior  
- Identifying high-value customer segments  
- Understanding how customer value differs across groups  

These insights can help businesses design more effective marketing and customer retention strategies.

---

# Business Questions

This project aims to answer the following questions:

- How long do customers remain active after their first purchase?
- How quickly does customer retention decline?
- Which cohorts show stronger engagement over time?
- Which customers generate the highest value for the business?
- How can customers be segmented based on purchasing behavior?

---

# Dataset

The dataset contains transactional and customer information for a bike and cycling accessories retailer.

Three main datasets were used.

## Transactions

Contains customer purchase records.

Key fields include:

- transaction_id  
- product_id  
- customer_id  
- transaction_date  
- brand  
- product_line  
- list_price  
- standard_cost  

## CustomerDemographic

Contains customer profile information.

Examples include:

- gender  
- age  
- job_industry_category  
- wealth_segment  
- car_ownership  
- tenure  

## CustomerAddress

Contains customer location information.

Key variables include:

- postcode  
- state  
- property_valuation  

These tables were merged using **customer_id** to enrich the analysis.

---

# Tools & Technologies

The analysis was conducted using **Python**.

Libraries used include:

- **Pandas** — data cleaning and transformation  
- **NumPy** — numerical operations  
- **Matplotlib** — data visualization  
- **Seaborn** — statistical visualization  

The project was implemented in **Jupyter Notebook**.

---

# Analysis Workflow

The project follows a typical data analytics workflow.

## 1. Data Loading

Transaction, demographic, and address datasets were loaded and inspected to understand their structure.

## 2. Data Cleaning

Preprocessing steps included:

- handling missing values  
- converting date formats  
- checking duplicates  
- validating transaction records  

These steps ensured the dataset was suitable for further analysis.

## 3. Exploratory Data Analysis (EDA)

Initial exploration focused on:

- transaction distribution  
- product category patterns  
- customer demographic characteristics  
- price and product distributions  

EDA provided an overview of customer purchasing behaviour.

---

# Cohort Analysis

Cohort analysis groups customers based on the **month of their first purchase**.

Each cohort represents a group of customers who started purchasing in the same time period.

The analysis measures:

- number of returning customers  
- retention rate over time  
- cohort engagement trends  

Retention heatmaps were used to visualize how customer activity evolves across different cohorts.

This allows businesses to observe how customer engagement declines or stabilizes over time.

---

# RFM Segmentation Analysis

To further understand customer value, **RFM segmentation** was performed.

RFM stands for:

- **Recency** — how recently a customer made a purchase  
- **Frequency** — how often the customer purchases  
- **Monetary** — how much the customer spends  

Each customer was assigned scores based on these three metrics and then grouped into different customer segments.

Typical segments include:

- High-value loyal customers  
- Frequent buyers  
- Potential loyal customers  
- At-risk customers  
- Low-value customers  

This segmentation helps businesses:

- identify their most valuable customers  
- design targeted marketing campaigns  
- improve customer retention strategies

---

# Key Insights

- The analysis revealed several key insights.

- Customer retention typically declines significantly after the first few months, highlighting the importance of early customer engagement.

- Cohort analysis shows that different acquisition periods demonstrate different retention patterns, suggesting potential seasonal or campaign-driven effects.

- RFM segmentation identifies a relatively small group of customers that generate a large proportion of revenue.

- Understanding these high-value customers allows businesses to focus retention efforts where they matter most.
