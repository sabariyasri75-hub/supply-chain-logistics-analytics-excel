# 📦 Supply Chain & Logistics Analytics Using Excel

An interactive Excel dashboard project analysing e-commerce supply chain operations, delivery performance, order processing efficiency, and freight cost distribution using the Olist Brazilian E-Commerce Dataset.

---

## 📊 Excel Dashboard

**Download Excel Workbook:**  
[Click here to view/download the Excel Dashboard](https://docs.google.com/spreadsheets/d/1EB4sn2lhtiOCHdPzly0818T7lU2tlnKv/edit?usp=drive_link&ouid=113073684840403773887&rtpof=true&sd=true)

## Project Overview

This project focuses on analysing supply chain and logistics operations using Microsoft Excel and the Olist Brazilian E-Commerce Dataset.

The analysis evaluates delivery efficiency, order processing performance, order status distribution, and freight cost patterns across different customer states.

Excel Power Pivot and the Data Model were used to establish relationships between multiple datasets. Calculated columns were developed to derive delivery and processing metrics, while PivotTables were used to summarise and analyse operational data.

An interactive dashboard was developed using Pivot Charts, KPI cards, and slicers to provide a consolidated view of supply chain performance.

## Business Problem

Efficient supply chain and logistics management is essential for ensuring timely deliveries, controlling transportation expenses, and maintaining customer satisfaction.

Businesses need to monitor delivery delays, order processing time, and freight costs to identify operational inefficiencies and understand logistics performance.

This project addresses these requirements by analysing historical e-commerce transaction data and presenting key operational metrics through an interactive Excel dashboard.

## Project Objectives

- Analyse overall order volume and delivery performance.
- Measure on-time delivery rates and delivery delays.
- Evaluate average delivery time and order processing time.
- Examine order status distribution.
- Analyse freight cost patterns across customer states.
- Identify monthly and yearly trends in logistics operations.
- Develop an interactive dashboard for monitoring supply chain performance.

## Dataset Description

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

The dataset contains anonymised commercial data from Olist, a Brazilian e-commerce platform, covering the period from September 2016 to October 2018.

It consists of nine CSV files representing different aspects of the e-commerce business.

| Dataset                      |   Records |
| ---------------------------- | --------: |
| Orders                       |    99,441 |
| Order Items                  |   112,650 |
| Customers                    |    99,441 |
| Sellers                      |     3,095 |
| Products                     |    32,951 |
| Order Payments               |   103,886 |
| Order Reviews                |   104,719 |
| Geolocation                  | 1,000,163 |
| Product Category Translation |        71 |

The datasets provide information about customers, sellers, products, orders, payments, reviews, delivery dates, and geographical locations.

## &#x20;Tools & Technologies

| Tool / Feature       | Purpose                                     |
| -------------------- | ------------------------------------------- |
| Microsoft Excel 2019 | Data analysis and dashboard development     |
| Power Pivot          | Data modelling and calculated columns       |
| Excel Data Model     | Storing and connecting multiple datasets    |
| Manage Relationships | Establishing relationships between tables   |
| Calculated Columns   | Deriving delivery and processing metrics    |
| PivotTables          | Data summarisation and analysis             |
| PivotCharts          | Visual representation of analytical results |
| Slicers              | Interactive dashboard filtering             |

## Data Preparation & Quality Assessment

The original Olist CSV datasets were imported directly into Excel.

Data inspection and quality assessment were performed within Excel before using the datasets in the Data Model.

The following checks were carried out:

- Checked for duplicate records in relevant key columns.
- Identified missing and blank values.
- Validated column data types.
- Examined zero and negative values in numerical columns.
- Reviewed data consistency across different tables.
- Evaluated data quality issues based on analytical requirements.

The data types were reviewed and corrected where necessary. Records were retained based on the inspection and analytical requirements.

## Data Modelling

Power Pivot and the Excel Data Model were used to organise and connect multiple datasets.

The **Manage Relationships** feature was used to establish relationships between tables through common key columns.

The data modelling process included:

- Loading multiple datasets into the Excel Data Model.
- Establishing relationships between related tables.
- Connecting order, customer, seller, product, payment, and review information.
- Creating calculated columns using Power Pivot.
- Using the connected Data Model as the source for PivotTables.

This approach enabled analysis across multiple related datasets without combining everything into a single worksheet.

## Calculated Columns

Calculated columns were created in the Orders table using Power Pivot.

| Calculated Column     | Description                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- |
| Delivery Status       | Classifies delivered orders as On Time or Late based on actual and estimated delivery dates |
| Delivery Days         | Calculates the time taken from order purchase to customer delivery                          |
| Delivery Delay Days   | Measures the number of days of delivery delay                                               |
| Order Processing Days | Measures the time between order purchase and handover to the carrier                        |

These calculated columns supported the analysis of delivery efficiency and order processing performance.

## Key Performance Indicators (KPIs)

Seven KPIs were developed to monitor supply chain and logistics performance.

| No. | KPI                            | Description                                                                       |
| --- | ------------------------------ | --------------------------------------------------------------------------------- |
| 1   | Total Orders                   | Total number of orders received                                                   |
| 2   | Delivered Orders               | Number of successfully delivered orders                                           |
| 3   | On-Time Delivery Rate (%)      | Percentage of delivered orders completed on or before the estimated delivery date |
| 4   | Average Delivery Time (Days)   | Average time taken from purchase to customer delivery                             |
| 5   | Average Delivery Delay (Days)  | Average delay for late deliveries                                                 |
| 6   | Total Freight Cost             | Total freight expenses                                                            |
| 7   | Average Freight Cost per Order | Average freight expense per order                                                 |

## Dashboard Development

An interactive Excel dashboard was developed using PivotTables and PivotCharts.

The dashboard includes the following visualizations:

| No. | Visualization                         | Purpose                                                                |
| --- | ------------------------------------- | ---------------------------------------------------------------------- |
| 1   | Monthly Average Delivery Time Trend   | Analyses changes in average delivery time across months                |
| 2   | Order Status Distribution             | Displays the distribution of orders across different statuses          |
| 3   | Yearly Freight Cost Trend             | Examines freight cost patterns across quarters and years               |
| 4   | Freight Cost by Customer State        | Identifies the distribution of freight expenses across customer states |
| 5   | Monthly Average Order Processing Time | Analyses monthly changes in order processing duration                  |

## Dashboard Preview

### Dashboard KPI Results

The completed dashboard displays the following results:

| KPI                            | Dashboard Value |
| ------------------------------ | --------------: |
| Total Orders                   |          99,441 |
| Delivered Orders               |          96,478 |
| On-Time Delivery Rate          |          91.89% |
| Average Delivery Time          |      12.50 Days |
| Average Delivery Delay         |       8.87 Days |
| Total Freight Cost             |      ₹22,51,910 |
| Average Freight Cost per Order |          ₹22.82 |

## Key Business Insights

1. **Delivery Performance:** The on-time delivery rate is 91.89%, indicating that most delivered orders reached customers on or before their estimated delivery dates.

2. **Delivery Duration:** The average delivery time is 12.50 days, providing an overview of the time taken to fulfil customer orders.

3. **Delivery Delays:** The average delivery delay is 8.87 days, highlighting the importance of monitoring late deliveries and improving delivery efficiency.

4. **Order Volume:** Out of 99,441 total orders, 96,478 orders were successfully delivered.

5. **Order Processing Efficiency:** Monthly order processing trends show variations in the time taken for orders to be handed over to carriers.

6. **Freight Cost Distribution:** Freight cost analysis across customer states helps identify geographical differences in shipping expenses.

7. **Time-Based Trends:** Monthly delivery time and quarterly freight cost visualizations help examine changes in logistics performance over the dataset period.

## Business Recommendations

Based on the analytical areas covered in the dashboard, the following recommendations can support supply chain performance improvement:

- Monitor late deliveries to identify opportunities for improving delivery efficiency.
- Investigate factors contributing to longer order processing times.
- Evaluate regional freight cost variations to identify potential cost-optimisation opportunities.
- Track monthly delivery trends to monitor changes in operational performance.
- Regularly monitor key logistics KPIs to support data-driven decision-making.

## Interactive Features

The dashboard includes four slicers for interactive filtering:

- **Year:** Filter performance by year.
- **Product Category:** Explore results by product category.
- **Customer State:** Analyse customer-side geographical performance.
- **Seller State:** Filter results based on seller location.

These slicers allow users to explore different dimensions of the dataset and interact with dashboard visualizations.

## Conclusion

This project demonstrates the application of Microsoft Excel for analysing supply chain and logistics operations using real-world e-commerce data.

By combining Power Pivot, relational data modelling, calculated columns, PivotTables, and interactive dashboard visualizations, the project provides insights into delivery performance, order processing efficiency, and freight cost distribution.

The project also demonstrates practical data analytics skills, including data quality assessment, data modelling, KPI development, and interactive dashboard creation.

## Dataset Source

**Olist Brazilian E-Commerce Public Dataset**

[Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**Dataset Period:** September 2016 – October 2018

---

**Project Category:** Data Analytics | Supply Chain Analytics&#x20;

**Developed Using:** Microsoft Excel 2019
