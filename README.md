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

## Page 2: Branch Performance
This page focuses on comparing the performance of individual restaurant locations.It helps management understand whether all branches are performing equally and which locations deserve additional attention.

## Key Metrics:
* Revenue by Branch
* Gross Profit by Branch
* Gross Profit Margin by Branch
* Total Orders by Branch
* Average Order Value by Branch
## Visualizations:
* Branch revenue ranking.
* Branch profitability comparison.
* Revenue contribution by location.
* Branch performance comparison.
* Branch performance by order type.
* Order status distribution across branches.
## Business Questions Answered:
* Which branch generates the highest revenue?
* Which branch is the most profitable?
* Are some branches generating high revenue but lower margins?
* Which locations need operational or commercial improvements?

![Dashboard](Branch.png)
  
## Page 3: Product Performance
This page examines the performance of individual menu items and product categories.It helps management understand what customers are buying and which products contribute most to business performance.

## Key Metrics:
* Top-Selling Product
* Top Revenue-Generating Product
* Units Sold
* Revenue by Category
* Gross Profit by Product
## Visualizations:
* Top products by revenue.
* Top products by quantity sold.
* Top products by gross profit.
* Category contribution to revenue.
* Gross profit margin by category.
* Product profitability comparison.
## Business Questions Answered

* Which products are the most popular?
* Which products generate the highest revenue?
* Are the best-selling products also the most profitable?
* Which categories contribute most to total sales?
* Which products may require pricing or menu adjustments?

![Dashboard](Product.png)

 ## Page 4: Customer Analysis

This page focuses on understanding customer purchasing behaviour and identifying opportunities to improve customer retention.

Rather than looking at customers simply as individual transactions, the analysis investigates their relationship with the restaurant over time.

#### **Key Metrics**

* Total Customers
* Active Customers
* New Customers
* Repeat Customer Rate
* Average Orders per Customer
* Customer Lifetime Value

#### **Visualizations**

* Customer purchasing frequency segmentation.
* Customer revenue contribution.
* One-time versus returning customers.
* Customer order frequency.
* Top customer contribution to revenue.
* Customer purchasing behaviour.

#### **Business Questions Answered**

* How many customers are actively purchasing?
* How many customers are returning?
* How frequently do customers place orders?
* Which customer segments contribute most to revenue?
* Is the restaurant retaining its customers?
* Are a small number of customers responsible for a large proportion of revenue?

![Dashboard](Customers.png)

## Page 5: Operations & Time Analysis

This page investigates when customers place orders and how the restaurant performs operationally.

Understanding demand patterns helps management plan staffing, kitchen capacity, and daily operations more effectively.

#### **Key Metrics**

* Total Orders
* Completed Orders
* Cancelled Orders
* Cancellation Rate
* Refund Rate
* Average Orders per Hour

#### **Visualizations**

* Orders by weekday.
* Orders by hour.
* Weekday and hour heatmap.
* Order type distribution.
* Order status analysis.
* Daily and monthly order trends.

#### **Business Questions Answered**

* Which days experience the highest demand?
* What are the busiest hours?
* When does the restaurant experience lower demand?
* Are cancellations occurring more frequently during certain periods?
* How should staffing and operational resources be distributed?

![Dashboard](Operations.png)

## Business Recommendations

The purpose of the analysis is not simply to present numbers but to help restaurant management identify opportunities and make better decisions.

The following are the main areas where the analysis can support business improvement:

### **1. Improve Menu Performance**

* Use product and category performance to identify popular and profitable menu items.
* Give greater attention to products that contribute strongly to both revenue and gross profit.
* Review products that consistently generate weak financial returns and investigate whether their pricing, ingredient costs, or menu positioning should be adjusted.

### **2. Strengthen Customer Retention**

* Use customer frequency and repeat-purchase analysis to identify customers who purchase regularly and those who have stopped returning.
* Develop loyalty initiatives and targeted promotions to encourage repeat purchases.
* Focus on building long-term customer relationships rather than depending entirely on acquiring new customers.

### **3. Improve Branch Performance**

* Compare revenue, order volume, and gross profit across locations.
* Investigate why certain branches outperform others and identify operational practices that could be adopted across the business.
* Provide additional operational attention and support to branches with consistently weaker performance.

### **4. Optimize Staffing and Operations**

* Use weekday and hourly order patterns to understand periods of high and low demand.
* Allocate employees and kitchen resources according to expected customer demand.
* Reduce unnecessary staffing costs during quiet periods while maintaining adequate service capacity during peak hours.

### **5. Review Discount Strategies**

* Evaluate the profitability of different discount levels before introducing promotional campaigns.
* Avoid relying on discounts simply to increase order volume.
* Prioritize promotions that generate additional sales while maintaining acceptable profit margins.

### **6. Monitor Business Performance Regularly**

* Use the executive dashboard to monitor important KPIs and identify changes in performance.
* Maintain regular monitoring so management can recognize emerging problems early and respond before they negatively affect the business.

## Conclusion

This project demonstrates how restaurant business data can be transformed into meaningful insights through data cleaning, SQL analysis, data modelling, and Power BI visualization.By bringing together financial performance, customer behaviour, product analysis, branch comparisons, and operational insights, the dashboard provides restaurant management with a clearer understanding of business performance.Ultimately, the project demonstrates the value of data analytics in identifying business opportunities, addressing operational challenges, and supporting informed decision-making.
