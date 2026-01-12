📊 Excel Sales Analysis & Dashboard Project
📁 Project Overview

This project demonstrates end-to-end data analysis using Microsoft Excel, starting from raw data cleaning to advanced analysis and interactive dashboard creation.
It is designed to showcase practical Excel skills commonly required in Data Analyst / Business Analyst roles.

📂 Dataset Description

File Name: Mohit_ExcelDashBoard.xlsx

The dataset contains customer purchase history with the following fields:

Column Name	Description
CustomerID	Unique customer identifier
CustomerName	Name of the customer
Product	Product purchased
ProductCategory	Category of the product
Quantity	Number of units purchased
UnitPrice	Price per unit
PurchaseDate	Date of purchase
PaymentMethod	Mode of payment
ReviewRating	Customer rating (1–5)
TotalPrice	Total order value
🧹 Data Cleaning & Preparation

The following steps were applied:

Removed duplicate records

Handled missing values

Converted PurchaseDate to proper date format

Ensured numeric consistency for Quantity, Price, and Ratings

Organized sheets with clear naming conventions

📊 Data Analysis & Key Insights
🔹 Key Metrics Calculated

Average Quantity per Order: ~4.6

Average Unit Price: ~₹395.7

Average Total Order Value: ~₹1814.8

Maximum Order Value: ₹6389.12

Top-Selling Product: Laptop

Review Ratings Range: 1 to 5 (Average ≈ 3)

🧮 Excel Functions Used

VLOOKUP

INDEX + MATCH

SUMIF

AVERAGE

MAX / MIN

IF and nested IF

Dynamic ranges

Named ranges

Example:
=INDEX(ProductRange, MATCH(MAX(TotalSalesRange), TotalSalesRange, 0))

📈 Data Visualization

The following charts were created:

Column Chart – Total Sales by Product

Line Chart – Monthly Sales Trend

Pie Chart – Payment Method Distribution

Additional features:

Conditional Formatting

Slicers for Product & Payment Method

Timeline filter for PurchaseDate

📊 Dashboard Features

Interactive Excel Dashboard

KPI summary section

Dynamic filtering using slicers & timeline

Clean and professional layout

📁 Sheet Structure

Raw_Data

Cleaned_Data

Analysis

Dashboard

Instructions

🎯 Skills Demonstrated

Data Cleaning & Transformation

Excel Formula Mastery

Pivot Tables & Charts

Business Insights Generation

Dashboard Design

Data Storytelling

🚀 How to Use

Open Mohit_ExcelDashBoard.xlsx

Navigate to the Dashboard sheet

Use slicers and timeline to interact with data

Review insights and trends dynamically

📌 Project Use Cases

Data Analyst Portfolio

Excel Practice Project

Interview Demonstration

Business Reporting

👤 Author

Mohit Shastri
Excel | Data Analytics | SQL | Dashboarding
