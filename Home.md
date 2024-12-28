Welcome to the Retail-Customer-Analysis wiki!
# Retail Customer Analysis Wiki

## Overview

This project provides an in-depth analysis of a retail customer dataset, merging data from multiple sources and performing various analytical tasks to derive key insights about customer behavior, product performance, and store efficiency. The analysis leverages data on customer demographics, transactions, and product categories.

The main objective is to generate useful metrics and reports that help retail managers make data-driven decisions for improving sales, customer engagement, and operational efficiency.

---

## Dataset Overview

The dataset consists of three key parts:

1. **Customer Data**: Information about customers, including demographics such as age, gender, location, etc.
2. **Transaction Data**: Transaction details such as the transaction date, amount, product purchased, etc.
3. **Product Hierarchy**: Information about the products, including categories, sub-categories, and specific product details.

These data sets are merged to create a comprehensive view of customer behavior and sales trends.

---

## Key Analytical Tasks

### 1. **Data Merging**

We start by merging the three datasets (`Customer`, `Product Hierarchy`, and `Transaction`) to create a unified dataset (`Customer_Final`) for analysis. The goal is to ensure that all customers who have made transactions are included.

### 2. **Summary Report**

We perform several data summarization tasks:
- **Column names and data types**: To understand the structure of the merged dataset.
- **Top/Bottom 10 Observations**: Display the first and last 10 rows to give an overview of the data.
- **Five-number summary**: Compute min, Q1, median, Q3, and max for continuous variables.
- **Frequency tables**: Generate frequency distributions for all categorical variables.

### 3. **Data Visualizations**

Visualizations are key for understanding trends and distributions in the data:
- **Histograms**: For continuous variables like transaction amount, age, etc.
- **Bar Charts**: For categorical variables such as gender, store type, city code, etc.

### 4. **Business Metrics Calculation**

We calculate key business metrics that help us understand the retail operations:
- **Transaction Period**: Analyze the time range covered by the available data.
- **Negative Transactions**: Count the number of transactions with a negative amount, identifying any issues with returns or errors.

### 5. **Gender-Based Product Popularity Analysis**

We identify which product categories are more popular among female versus male customers to tailor marketing efforts.

### 6. **City-Based Customer Analysis**

We analyze the distribution of customers across different cities and identify the city with the most customers.

### 7. **Store Performance Analysis**

We evaluate store performance in terms of product sales:
- Identify which store type sells the maximum number of products by value and quantity.

### 8. **Category Earnings from Flagship Stores**

We calculate the total amount earned from specific product categories (Electronics and Clothing) in Flagship Stores.

### 9. **Male Customer Electronics Earnings**

We calculate the total earnings generated from male customers in the Electronics product category.

### 10. **High-Transaction Customers**

Identify customers who have made more than 10 unique transactions after removing all transactions with negative amounts. This helps identify loyal customers.

### 11. **Age-Specific Spending Analysis**

For customers aged between 25-35:
- Calculate the total amount spent on “Electronics” and “Books”.
- Calculate the total amount spent between 1st January 2014 and 1st March 2014.

---

## How to Use the Repository

### 1. **Clone the Repository**

To begin using this repository, clone it using:

```bash
git clone <repo-url>

---

## Inferences & Insights

Some of the valuable insights that can be derived from this analysis include:

- **Gender-based Product Preferences**:  
  Understanding which product categories are more popular among male versus female customers.

- **City-Specific Customer Insights**:  
  Identifying which cities have the highest customer base and what percentage of customers they represent.

- **Store Type Performance**:  
  Recognizing which store type performs the best in terms of sales volume and product quantity.

- **Top Revenue-Generating Categories**:  
  Understanding which categories, such as Electronics and Clothing, contribute significantly to total earnings.

- **Customer Segmentation**:  
  Analyzing specific customer segments, such as those with frequent transactions or those aged 25-35, for targeted marketing.

