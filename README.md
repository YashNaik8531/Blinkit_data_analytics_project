# Blinkit – Product, Performance, Profit & Sales Analysis

## 1. Project Overview

This project focuses on analyzing Blinkit's product performance, sales, and profitability using a dataset containing **13,000 products across 10 Indian cities**.

The objective is to identify key business trends and understand how product categories, brands, discounts, delivery time, and other factors influence revenue and profitability.

The project follows an end-to-end data analytics workflow, starting with data loading and cleaning in Python, followed by SQL-based analysis in PostgreSQL, and finally building an interactive Power BI dashboard.

## 2. Dataset

- **Total Records:** 13,000
- **Total Columns:** 29
- **Product Categories:** 8
- **Unique Brands:** 28
- **Cities Covered:** 10

### Key Dataset Attributes

- Product ID and Product Name
- Category and Brand
- Price and Final Price
- Discount Percentage
- Product Rating and Reviews
- Delivery Time and Delivery Status
- City and Seller
- Stock and Sold Quantity
- Profit Margin
- Offer Type
- Estimated Revenue and Estimated Profit
- Discount Amount and Total Discount Cost
- Shelf Life

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning and EDA |
| Pandas | Data manipulation and analysis |
| Jupyter Notebook | Python-based analysis |
| PostgreSQL | Database management and SQL analysis |
| SQL | Business queries and data analysis |
| Power BI | Interactive dashboard development |
| Gamma | Project presentation (PPT) |

## 4. Project Workflow

### Step 1: Data Loading & Exploratory Data Analysis (Python)

- Imported the dataset using Pandas.
- Explored dataset structure using `df.info()` and `df.describe()`.
- Examined data types, missing values and statistical summaries.
- Explored important product and business attributes.

### Step 2: Data Cleaning & Feature Engineering

- Removed unnecessary columns (`weight_g` and `packaging_type`).
- Replaced missing values in `offer_type` with "No offer".
- Standardized column names using snake_case.
- Created new calculated columns:
  - **Estimated Revenue:** Final Price × Sold Quantity
  - **Estimated Profit:** Estimated Revenue × Profit Margin %
  - **Discount Amount:** Original Price − Final Price
  - **Total Discount Cost:** Discount Amount × Sold Quantity

### Step 3: PostgreSQL & SQL Analysis

Connected Python with PostgreSQL and imported the cleaned dataset for further analysis.

Performed SQL queries to investigate:

- Profitability across product categories.
- Average profit comparison between low-discount and high-discount products.
- Distribution of discounted products across categories.
- Brand-wise average estimated profit.
- Top 10 brands by total units sold.
- Top 10 brands by average actual price per product.
- Category-wise discount expenditure.
- Relationship between delivery time and product ratings.
- Impact of discounts on product sales.
- Shelf-life comparison across product categories.

### Step 4: Power BI Dashboard Development

Developed an interactive dashboard to visualize business performance across three major areas:

- **Business Overview:** Total products, estimated revenue, estimated profit, discount expenditure and net expense.
- **Product & Brand Analysis:** Category-wise profitability, profit margins, stock, sales volume and brand performance.
- **City Analysis:** City-wise estimated profit, sales, discount expenditure and offer-type performance.

Added interactive filters for cities, offer types and organic products to support deeper analysis.

### Step 5: Project Report & Presentation

- Prepared a detailed project report documenting the methodology, SQL analysis, dashboard and business insights.
- Created a PowerPoint presentation using Gamma to communicate the project findings and recommendations.

## 5. Dashboard Preview

The Power BI dashboard provides an overview of Blinkit's business performance.

### Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Unique Products | 13,000 |
| Net Estimated Revenue | ₹509 Million |
| Net Estimated Profit | ₹115 Million |
| Total Discount Cost | ₹56 Million |
| Net Expense | ₹394 Million |

### Dashboard Analysis

The dashboard covers:

- Product Category Performance
- Brand Profitability and Sales
- City-wise Business Performance
- Discount and Offer Analysis
- Stock and Sales Quantity Analysis


## 6. Key Findings & Business Insights

The analysis generated several important business insights:

1. **Discount Impact on Profitability:** Products with discounts of 15% or more generate approximately 14.5% lower average profit compared to products with lower discounts.

2. **Category Performance:** Household and Personal Care contribute approximately 43% of total estimated profit, despite accounting for only 24% of products.

3. **Brand Performance:** Britannia leads in total units sold with 162,780 units, while Harpic leads in average estimated profit per product.

4. **Discount Expenditure:** The company spends approximately ₹56 million on discounts, which is nearly half of its estimated profit of ₹115 million.

5. **City-wise Performance:** Estimated profit is relatively consistent across the 10 cities, indicating that product categories and brands may have a stronger influence on profitability than geographical location.

6. **Delivery Performance:** Faster delivery has only a small difference in average product ratings, suggesting that delivery speed alone may not significantly influence customer ratings.

7. **Shelf-Life Analysis:** Household, Personal Care and Grocery products have comparatively longer shelf lives and higher average profits.

### Business Recommendations

- Review high-discount offers, especially in categories where profitability is affected.
- Focus on profitable product categories and high-performing brands.
- Maintain sufficient stock of products generating higher profits.
- Make discount strategies more targeted instead of applying similar discount levels across categories.
- Evaluate promotional offers based on their actual contribution to sales and profitability.
- Monitor competitor performance while making pricing and discount decisions.

## 7. How to Run the Project

Follow these steps to reproduce the analysis:

**Prerequisites:**
- Python 3.x
- Jupyter Notebook
- PostgreSQL
- Power BI Desktop

**Step 1: Clone the repository**

```bash
git clone <your-repository-link>
cd blinkit-data-analytics
```

**Step 2: Install required Python libraries**

```bash
pip install pandas numpy sqlalchemy psycopg2-binary jupyter
```

**Step 3: Load the dataset**

Place the dataset in the project directory and load it using:

```python
import pandas as pd

df = pd.read_csv("blinkit_dataset.csv")
```

**Step 4: Perform data cleaning and EDA**

Run the Jupyter Notebook to execute the data exploration, cleaning and feature engineering steps.

**Step 5: Connect PostgreSQL**

Configure your PostgreSQL database connection and import the cleaned dataset.

**Step 6: Execute SQL queries**

Run the SQL queries to perform business analysis and generate insights.

**Step 7: Open the Power BI dashboard**

Open the `.pbix` file in Power BI Desktop and configure the database connection if required.

## 8. Project Deliverables

- Python Notebook – Data Cleaning, EDA and Feature Engineering
- PostgreSQL – SQL Queries and Business Analysis
- Power BI – Interactive Business Dashboard
- Project Report – Detailed Analysis and Findings
- Gamma Presentation – Project Summary and Recommendations

## 9. Conclusion

This project demonstrates an end-to-end data analytics workflow using Python, PostgreSQL and Power BI.

By combining data cleaning, exploratory analysis, SQL queries and interactive visualizations, the project identifies important patterns in product sales, profitability, discount expenditure and business performance.

The findings provide data-driven recommendations to help improve profitability, optimize discount strategies and support better business decisions.

---

**Project Domain:** Retail & E-commerce Analytics  
**Project Type:** End-to-End Data Analytics  
**Tools:** Python | Pandas | PostgreSQL | SQL | Power BI | Gamma
