# E-Commerce Return Analysis & Loss Reduction Strategy

## Project Overview
Product returns are a significant challenge for e-commerce businesses because they increase operational costs, reduce profitability, and create inventory management complexities. The objective of this project was to analyze e-commerce transaction and return data to identify the factors associated with product returns and provide recommendations to reduce return-related losses while maintaining customer satisfaction.

The project followed a complete data analytics workflow, including data quality assessment, data cleaning, exploratory data analysis (EDA), insight generation, and dashboard development using Tableau.

## Dataset Overview
The dataset contains **34,500 customer orders** and **19 variables** covering:
* Customer information
* Product information
* Order details
* Return information
* Financial metrics
Each record represents a single customer order and includes information related to purchased products, payment methods, discounts, return status, return reasons, shipping costs, and profitability measures.

## Tools Used
* Python
* Pandas
* Excel
* Tableau

## Project Workflow
1. Business Understanding
2. Data Quality Assessment
3. Data Cleaning and Preparation
4. Exploratory Data Analysis (EDA)
5. Insight Generation
6. Dashboard Development
7. Business Recommendations

## Data Preparation Summary
### Key Findings
* Dataset contains **34,500 records** and **19 variables**.
* No duplicate records were identified.
* Missing values in `request_date` and `return_reason` were expected because non-returned orders do not have return requests.
* Date columns were converted into proper datetime format.
* Data types and categorical values were validated.
* No significant business-rule violations were identified.
* The dataset was considered suitable for exploratory data analysis.

## Key Business Questions
1. What is the overall return rate across all orders?
2. Which product categories experience the highest return rates?
3. Does the level of discount influence return behavior?
4. Are certain regions associated with higher return rates?
5. What are the most common reasons for product returns?
6. Which customer groups are more likely to return products?
7. What financial impact do returns have on profitability and operational costs?
8. What actions can the business take to reduce return-related losses while maintaining customer satisfaction?

## Exploratory Data Analysis
The analysis focused on understanding return behavior from multiple perspectives:
### Customer Characteristics
* Customer Age
* Customer Gender

### Order Characteristics
* Region
* Payment Method
* Discount Levels
* Order Value

### Product Characteristics
* Product Category
* Product Price
* Quantity Purchased

### Financial Impact
* Shipping Cost
* Profit Margin

## Key Findings
### Overall Return Rate
The overall return rate was **5.52%**, indicating that most orders were successfully retained.

### Main Reasons for Returns
The most common return reasons were:
* Not as described
* No longer needed
* Defective products
* Missing or wrong item
Product-related issues accounted for approximately half of all returns.

### Category Performance
* Fashion - 8.28%
* Electronics - 7.30%
* Home - 5.65%
* Sports - 4.94%
* Toys - 4.94%
* Beauty - 3.78%
* Grocery - 1.31%
Fashion and Electronics experienced the highest return rates.

### Customer and Operational Factors
The analysis found little variation in return rates across:
* Age groups
* Gender
* Region
* Payment method
* Discount levels
This suggests that return behaviour is driven more by product-related factors than by customer demographics or operational characteristics.

### Financial Insights
Higher-value categories such as Electronics generated stronger average profitability but also experienced higher return rates, highlighting a trade-off between profitability and return risk.

## Business Recommendations
Based on the findings, the following actions are recommended:
1. Improve product descriptions and product images to reduce expectation mismatches.
2. Strengthen quality control procedures for high-return categories.
3. Reduce fulfilment errors that result in missing or incorrect items.
4. Prioritise return reduction efforts in Fashion and Electronics categories.
5. Continuously monitor category-level return trends and return reasons.

## Dashboard
The Tableau dashboard provides an interactive view of:
* Total Orders
* Returned Orders
* Return Rate
* Top Return Reasons
* Return Rate by Category
* Return Reasons by Category

### Dashboard Preview
![Dashboard](C:\Users\asus\Documents\E-Commerce Return Analysis\dashboard\return_analysis_dashboard.png)

## Repository Structure
```text
E-Commerce Return Analysis/
│
├── data/
│   ├── raw_data.csv
│   └── cleaned_data.csv
│
├── dashboard/
│   ├── e-commerce_return_analysis.twbx
│   └── return_analysis_dashboard.png
│
├── reports/
│   └── E-Commerce Product Return Analysis Report.pdf
│
├── README.md
│
└── code/
    └── data_quality_and_preparation.ipynb
```

## Author
**Ojas Tijore**
This project was completed as part of my data analytics learning journey to strengthen practical skills in data cleaning, exploratory data analysis, dashboard development, and business-focused problem solving.
