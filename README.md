## Restaurant Intelligence & Business Analytics

## Introduction

The restaurant industry generates a significant amount of data through daily transactions, customer orders, product sales, and branch operations. However, turning this information into meaningful business decisions requires proper analysis.This project focuses on analysing restaurant business data to understand overall performance, customer behaviour, product profitability, branch performance, and operational efficiency.Using Excel, MySQL, and Power BI, I developed an end-to-end analytics solution that transforms raw data into actionable insights, helping restaurant management make informed decisions and identify opportunities for improvement.

## Business Problem Statement
Restaurant management needs a clear understanding of what drives business performance and where improvements are necessary.

## This project addresses important business questions, including:

* Which branches generate the highest revenue and profit?
* Which products and categories perform best?
* Are customers returning regularly?
* When does the restaurant experience the highest demand?
* Are discounts improving sales without significantly reducing profitability?
* Which areas of the business require attention?
* The objective is to provide a consolidated view of business performance through data analysis and interactive reporting.

 ## Data Sourcing and Dataset Description

The project uses structured restaurant business data covering four main areas:

| Dataset | Description |
| :--- | :--- |
| **Sales / Orders** | Transaction records, order dates, quantities, prices, discounts, costs, and profit. |
| **Customers** | Customer information used to analyse purchasing frequency and retention. |
| **Products** | Menu items and product categories used for sales and profitability analysis. |
| **Branches / Stores** | Restaurant location information used to compare branch performance. |

Each dataset provides a different perspective on the business, allowing information to be combined for more comprehensive analysis.

## Data Transformation and Cleaning

Before analysis, the datasets were inspected and prepared to improve data quality and reliability.

* The preparation process included:

* Checking missing values and duplicate records.

* Standardizing inconsistent text and date formats.

* Reviewing numerical values for inconsistencies.

* Checking identifiers and relationships between datasets.

* Validating sales, cost, discount, and profit calculations.

* Preparing the data for SQL analysis and Power BI reporting.

Original data was preserved while separate working copies were used for cleaning and transformation.

![Dashboard](Dashboard.png)

## Data Modelling and Relationships
After preparing the data, the next step was to organize it into a data model in Power BI.The purpose of data modelling is to establish how different datasets connect to one another.This allows information from different tables to work together when calculating KPIs and creating interactive reports.The project follows a relational modelling approach, using the sales/orders table as the central transactional table.
## Main Relationships
To enable accurate multi-dimensional filtering across sales, customers, menu items, and store locations, the dataset was structured into a relational data model in Power BI connecting five core tables:

* **Orders to Order_details (One-to-Many `1:*`):** Each customer order (`Order_id`) can contain multiple line-item entries (`Detail_id`), allowing granular analysis of item quantities, discounts, sales revenue, and profit per transaction.
* **Products to Order_details (One-to-Many `1:*`):** Links each menu item (`Product_ID`) to its corresponding order line items, enabling category-level sales, pricing, and profitability comparisons.
* **Branches to Orders (One-to-Many `1:*`):** Connects each restaurant branch (`branch_id`) to all orders placed at that location, supporting regional and store-level performance tracking.
* **Branches to Customers (One-to-Many `1:*`):** Associates customers with their primary branch location (`branch_id`).
* **Customers to Orders (Inactive One-to-Many `1:*`):** Maps each customer (`Customer_ID`) to their order history. This relationship is kept inactive (indicated by the dotted line) to prevent circular filter ambiguity with the `Branches` table, and can be activated dynamically in DAX measures using `USERELATIONSHIP()` when analyzing customer-level purchasing behavior.

![Dashboard](Relatıonshıp.png)

## Dashboard Development and Visualizations
The final stage involved developing an interactive Power BI dashboard. The dashboard was organized into six dedicated pages, with each page focusing on a different aspect of restaurant performance. The objective was to make the information easy to understand while providing enough detail to support meaningful business decisions.

## Page 1: Executive Overview
This page provides management with a high-level understanding of the restaurant's overall performance.It brings together the most important business indicators in one place.
## Key Performance Indicators:
* Total Revenue
* Gross Profit
* Gross Profit Margin
* Total Orders
* Average Order Value
* Order Completion Rate
## Visualizations:
* Revenue trends over time.
* Revenue contribution by branch.
* Revenue by product category.
* Order status distribution.
* Overall business performance indicators.
## Business Questions Answered:
* How is the restaurant performing overall?
* Is revenue increasing or decreasing?
* How much profit is the business generating?
* Which branches contribute most to total revenue?
* What is the overall order completion rate?

![Dashboard](Executive.png)
