# Customer Shopping Behavior Analysis - Data Analytics Project

![Dashboard Preview](dashboard.png)

## 📊 Project Overview

This project demonstrates a corporate-grade end-to-end data analytics workflow, translating raw customer shopping data into strategic business intelligence. The analysis covers data preparation, SQL-based business analysis, and interactive Power BI visualization.

---

## 🎯 Business Objective

Analyze customer shopping behavior to:
- Understand customer segments and loyalty patterns
- Identify purchase drivers and trends
- Provide actionable insights for strategic decision-making

---

## 📁 Project Structure

| File | Description |
|------|-------------|
| `customer_shopping_behavior.csv` | Raw dataset containing customer transactions |
| `Customer_Shopping_Behavior_Analysis.ipynb` | Python data preparation & EDA |
| `customer_behaviour_sql_queries.sql` | SQL queries for business insights |
| `customer_behavior_dashboard.pbix` | Power BI interactive dashboard |
| `dashboard.png` | Dashboard visualization preview |
| `Customer-Shopping-Behavior-Analysis.pptx` | Presentation slides |
| `Business Problem Document.pdf` | Business context & problem statement |
| `Customer Shopping Behavior Analysis.pdf` | Detailed analysis report |

---

## 🔄 Workflow Summary

### 1️⃣ Data Preparation & EDA (Python)

**Key Steps:**
- Loaded and explored the customer shopping behavior dataset
- Performed data cleaning (handled missing values in Review Rating)
- Renamed columns to snake_case convention
- Created derived features:
  - `age_group`: Categorized customers into Young Adult, Adult, Middle-aged, Senior
  - `purchase_frequency_days`: Converted frequency text to numeric days
- Exported cleaned data to PostgreSQL database

**Python Libraries Used:**
- pandas
- numpy
- sqlalchemy
- psycopg2

---

### 2️⃣ Data Analysis (SQL)

**10 Business Queries Analyzed:**

| Query | Business Question |
|-------|-------------------|
| Q1 | Total revenue by gender |
| Q2 | High-spending customers who used discounts |
| Q3 | Top 5 products by average review rating |
| Q4 | Average purchase amount: Standard vs Express shipping |
| Q5 | Subscriber vs non-subscriber spending comparison |
| Q6 | Products with highest discount usage rate |
| Q7 | Customer segmentation (New/Returning/Loyal) |
| Q8 | Top 3 products per category |
| Q9 | Correlation between repeat buying and subscription |
| Q10 | Revenue contribution by age group |

---

### 3️⃣ Visualization & Insights (Power BI)

The interactive dashboard includes:
- 📈 Sales trends and patterns
- 👥 Customer segmentation visualization
- 🛍️ Product performance metrics
- 💰 Revenue analysis by category
- 📊 Age group and gender breakdowns

---

## 📈 Key Insights Discovered

Based on the SQL analysis and dashboard:

1. **Customer Segmentation**: Significant portion of customers fall into "Returning" and "Loyal" categories
2. **Subscription Impact**: Subscribers show different spending patterns vs non-subscribers
3. **Discount Sensitivity**: Certain products have higher discount redemption rates
4. **Shipping Preferences**: Standard shipping is more commonly used but Express shows higher average spend
5. **Age Demographics**: Different age groups contribute varying revenue amounts

---

## 🛠️ Technologies Used

| Category | Technology |
|----------|------------|
| Data Preparation | Python (pandas, numpy) |
| Database | PostgreSQL |
| Query Language | SQL |
| Visualization | Power BI |
| Documentation | Markdown, PDF |

---

## 🚀 How to Run This Project

### Prerequisites
- Python 3.x with pandas, numpy, sqlalchemy, psycopg2
- PostgreSQL installed and running
- Power BI Desktop (for .pbix file)

### Steps

1. **Set up PostgreSQL database:**
   - Create database named `customer_behaviour`
   - Update credentials in Jupyter notebook

2. **Run Python notebook:**
   - Open `Customer_Shopping_Behavior_Analysis.ipynb`
   - Execute cells to clean data and load to database

3. **Execute SQL queries:**
   - Run queries in `customer_behaviour_sql_queries.sql`
   - Analyze results for business insights

4. **View Dashboard:**
   - Open `customer_behavior_dashboard.pbix` in Power BI Desktop

---

## 📊 Dashboard Preview

![Customer Shopping Behavior Dashboard](dashboard.png)

---

## 📝 Report & Presentation

- **Detailed Report**: `Customer Shopping Behavior Analysis.pdf`
- **Presentation Slides**: `Customer-Shopping-Behavior-Analysis.pptx`

---

## 🎯 Business Recommendations

1. **Target High-Value Customers**: Focus marketing on repeat buyers with high purchase amounts
2. **Optimize Discount Strategy**: Analyze discount-sensitive product categories
3. **Subscription Growth**: Encourage subscriptions through exclusive offers
4. **Shipping Options**: Consider bundled shipping promotions
5. **Age-Based Marketing**: Tailor campaigns to different age group preferences

---

## 📌 Conclusion

This project demonstrates complete data analytics lifecycle - from raw data to actionable business insights. The combination of Python for data processing, SQL for business queries, and Power BI for visualization provides a comprehensive view of customer shopping behavior.

---

*Project completed as part of Corporate Data Analytics Workflow Demonstration*
