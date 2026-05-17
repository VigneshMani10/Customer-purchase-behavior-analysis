# Customer Shopping Behaviour Analysis

## Overview

This project focuses on analyzing customer shopping behaviour using transactional retail data. The analysis was performed using Python, SQL Server, and Power BI to identify customer purchasing patterns, product preferences, spending trends, and subscription behaviour.

The project follows a complete end-to-end data analytics workflow including:

* Data loading and cleaning
* Exploratory Data Analysis (EDA)
* SQL-based business analysis
* Interactive Power BI dashboard creation
* Business reporting and presentation

The objective of this project is to transform raw shopping data into meaningful business insights that can support strategic decision-making.

---

## Dataset

The dataset contains customer shopping transaction records collected from an e-commerce retail environment.

### Dataset Summary

* **Rows:** 3,900
* **Columns:** 18

### Key Features

* Customer demographics

  * Age
  * Gender
  * Location
  * Subscription Status

* Purchase details

  * Item Purchased
  * Category
  * Purchase Amount
  * Season
  * Size
  * Color

* Shopping behaviour

  * Discount Applied
  * Promo Code Used
  * Previous Purchases
  * Frequency of Purchases
  * Review Rating
  * Shipping Type

---

## Tools & Technologies Used

### Programming & Analysis

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

### Database

* Microsoft SQL Server (SSMS)

### Visualization

* Power BI

### Reporting & Presentation

* Microsoft PowerPoint
* Gamma AI

---

## Project Workflow

### 1. Data Loading & Exploration

* Loaded the dataset using Pandas
* Explored dataset structure and summary statistics
* Identified missing values and data inconsistencies

### 2. Data Cleaning

* Handled missing values in the `Review Rating` column
* Standardized column names into snake_case format
* Removed redundant columns
* Checked for duplicate and inconsistent records

### 3. Feature Engineering

* Created customer age groups using binning techniques
* Generated additional analytical columns for better insights

### 4. Exploratory Data Analysis (EDA)

Performed detailed analysis on:

* Customer purchase behaviour
* Revenue trends
* Product category performance
* Subscription patterns
* Shipping preferences
* Review ratings and discounts

### 5. SQL Analysis

Imported the cleaned dataset into SQL Server and performed business-focused SQL analysis including:

* Revenue by gender
* High-spending discount users
* Top-rated products
* Shipping type comparison
* Subscriber vs non-subscriber analysis
* Customer segmentation
* Revenue contribution by age group
* Top products by category

### 6. Dashboard Development

Built an interactive Power BI dashboard to visualize:

* Revenue insights
* Customer segmentation
* Product performance
* Subscription behaviour
* Purchase trends
* Shipping analysis

### 7. Reporting & Presentation

* Created a business insights report
* Designed a professional project presentation using Gamma AI

---

## Dashboard Highlights

The Power BI dashboard includes:

* KPI Cards
* Revenue trend analysis
* Customer segmentation visuals
* Product category performance charts
* Subscription analysis
* Interactive filters and slicers

---

## Key Business Insights

* Subscribers contributed higher average revenue compared to non-subscribers
* Loyal customers generated significant repeat purchases
* Certain products heavily relied on discounts for sales
* High-rated products showed stronger customer engagement
* Specific age groups contributed more to total revenue

---

## Business Recommendations

* Improve customer loyalty programs
* Promote subscription benefits to increase retention
* Optimize discount strategies
* Focus marketing on high-performing customer segments
* Highlight best-selling and top-rated products in campaigns

---

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <your_repository_link>
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### Step 3: Run Python Analysis

```bash
python analysis.py
```

### Step 4: Import Cleaned Dataset into SQL Server

* Open SQL Server Management Studio (SSMS)
* Create a database
* Import the cleaned CSV dataset

### Step 5: Execute SQL Queries

* Run the SQL scripts provided in the project

### Step 6: Open Power BI Dashboard

* Open the `.pbix` file in Power BI Desktop

---

## Project Outcome

This project demonstrates practical skills in:

* Data Cleaning
* Exploratory Data Analysis
* SQL Querying
* Data Visualization
* Business Intelligence
* Dashboard Development
* Business Reporting

The project reflects an end-to-end data analytics workflow suitable for real-world business analysis scenarios.
