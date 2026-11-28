# 🛒 Online Retail Data Analysis

## 📌 Project Overview

This project focuses on analyzing an Online Retail dataset using Python
and data analysis techniques. The main goal is to understand sales
performance, customer purchasing behavior, product trends, and business
growth opportunities.

The project includes data cleaning, exploratory data analysis (EDA), KPI
calculation, trend analysis, and data visualization to generate
meaningful business insights.

## 🎯 Project Objectives

-   Explore and understand the raw retail dataset.
-   Identify and handle missing values and duplicate records.
-   Clean and prepare data for accurate analysis.
-   Analyze sales performance and revenue.
-   Identify top-selling and top-revenue-generating products.
-   Understand customer purchasing patterns.
-   Analyze monthly sales trends and country-wise performance.
-   Create visualizations and provide business recommendations.

## 📂 Dataset

**Dataset Name:** Online Retail Dataset

**Source:** [UCI Machine Learning Repository -- Online
Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains online retail transactions with the following
important columns:

  Column        Description
  ------------- --------------------------------
  InvoiceNo     Transaction invoice number
  StockCode     Product identification code
  Description   Product name
  Quantity      Number of products purchased
  InvoiceDate   Date and time of transaction
  UnitPrice     Price per product
  CustomerID    Unique customer identification
  Country       Customer's country

## 🛠️ Tools and Technologies

-   **Python** -- Programming language
-   **Jupyter Notebook** -- Development environment
-   **Pandas** -- Data cleaning and manipulation
-   **NumPy** -- Numerical calculations
-   **Matplotlib** -- Data visualization
-   **Seaborn** -- Statistical visualization

## ⚙️ Project Workflow

### 1. Data Collection

-   Imported the Online Retail dataset.
-   Loaded the dataset into Jupyter Notebook using Pandas.

### 2. Data Understanding

-   Checked dataset shape and structure.
-   Examined column names and data types.
-   Identified missing values and duplicates.

### 3. Data Cleaning

-   Removed rows with missing product descriptions.
-   Removed records with missing important numeric and date values.
-   Removed blank or missing CustomerID values.
-   Removed duplicate records.
-   Excluded cancelled transactions from sales analysis.
-   Removed non-positive quantities and unit prices.
-   Created a Revenue column.

**Revenue Calculation:**

``` python
cleaned_df["Revenue"] = cleaned_df["Quantity"] * cleaned_df["UnitPrice"]
```

### 4. Exploratory Data Analysis (EDA)

Performed analysis to understand:

-   Total sales and revenue.
-   Best-selling products.
-   Highest revenue-generating products.
-   Customer purchasing patterns.
-   Country-wise sales performance.
-   Monthly sales trends.
-   Product performance.

### 5. Data Visualization

Created charts to understand business performance:

-   Top 10 Best-Selling Products.
-   Top 10 Revenue-Generating Products.
-   Least-Selling Products.
-   Product Revenue Contribution.
-   Average Product Price.
-   Monthly Sales Trends.
-   Country-wise Sales Analysis.

### 6. Business Insights

Identified important sales patterns and prepared recommendations to
support better business decisions.

## 📊 Key Performance Indicators (KPIs)

The following KPIs were calculated:

-   Total Revenue
-   Total Orders
-   Total Quantity Sold
-   Total Unique Customers
-   Average Order Value
-   Top-Selling Product
-   Top Revenue-Generating Product

## 📈 Results and Findings

The analysis helps identify:

-   Products generating the highest revenue.
-   Products with the highest sales quantity.
-   Products with lower sales performance.
-   Changes in monthly sales trends.
-   Countries contributing significantly to revenue.
-   Customer purchasing patterns.

*Note: Add your actual calculated KPI values and chart-based findings
here after completing the analysis.*

## 💡 Business Recommendations

-   Focus on promoting high-revenue products.
-   Improve marketing strategies for low-performing products.
-   Maintain sufficient inventory for popular products.
-   Identify important customer purchasing patterns.
-   Use monthly sales trends for better business planning.
-   Explore opportunities in high-performing countries.

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

``` bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

``` bash
cd Online-Retail-Data-Analysis
```

### Step 3: Install Required Libraries

``` bash
pip install pandas numpy matplotlib seaborn jupyter openpyxl
```

### Step 4: Start Jupyter Notebook

``` bash
jupyter notebook
```

### Step 5: Run the Project

Open the project `.ipynb` file and execute the notebook cells step by
step.

## 📁 Project Structure

``` text
Online-Retail-Data-Analysis/
│
├── dataset/
│   └── online_retail.xlsx
│
├── output/
│   └── cleaned_retail_data.csv
│
├── notebooks/
│   └── Online_Retail_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

*Folder and file names should match your actual GitHub repository.*

## 🚀 Conclusion

This project demonstrates how Python can be used to clean, analyze, and
visualize retail sales data. It provides useful insights into product
performance, customer behavior, revenue trends, and business
opportunities.

The project helped develop practical skills in data cleaning,
exploratory data analysis, KPI calculation, and data visualization.

## 👨‍💻 Author

**Prajwal Khake**

Data Science \| Python \| SQL \| Excel \| Data Analysis
