# 🛒 Superstore Data Analysis & Business Insights

This project performs an **Exploratory Data Analysis (EDA)** on a retail **Superstore dataset** to uncover key business insights related to **sales performance, profitability, customer behavior, and regional trends**.  
The analysis is designed to support **data-driven decision-making** for retail strategy, marketing, and operations.

---

## 📌 Project Overview

Retail businesses generate vast amounts of transactional data. Understanding this data is essential for:
- Identifying high and low-performing product categories
- Optimizing regional sales strategies
- Improving profitability and discount policies
- Understanding customer purchasing behavior

In this project, Python-based data analysis techniques are applied to extract actionable insights from historical sales data.

---

## 📂 Dataset

**Source:** [Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final/data)

### Dataset Features Include:
- **Order Information:** Order ID, Order Date, Ship Date
- **Customer Details:** Customer ID, Segment, Region
- **Product Details:** Category, Sub-Category, Product Name
- **Sales Metrics:** Sales, Quantity, Discount, Profit

The dataset represents real-world retail transactions across multiple regions and product categories.

---

## 🎯 Objectives

The key goals of this analysis are to:
* Understand overall sales and profit performance (day of the week, monthly, yearly, etc)
* Identify top-performing and underperforming product categories
* Analyze regional and segment-based sales trends
* Identify top 10 and worse 10 performing states by profit
* Examine the impact of discounts on profitability
* Provide clear, visual insights for business decision-making

---

## ⚙️ Tools & Technologies

- **Programming Language:** Python
- **Libraries Used:**
  - `pandas` – data manipulation and analysis
  - `numpy` – numerical computations
  - `matplotlib` & `seaborn` – data visualization
- **Environment:** Jupyter Notebook

---

## 🧩 Analysis Workflow

### 1️⃣ Data Loading & Inspection
- Loaded the Superstore dataset into a Pandas DataFrame
- Examined dataset structure, column types, and shape
- Checked for missing values and duplicates

### 2️⃣ Data Cleaning & Preparation
- Converted date columns to proper datetime format
- Handled missing or inconsistent values
- Created additional derived features where necessary (e.g., order_year, order_month, order_weekday, profit_margin)

### 3️⃣ Exploratory Data Analysis (EDA)

The following analyses were performed:

#### 📈 Sales & Profit Overview
- Total sales and profit across the dataset
- Yearly, monthly and day of the week sales trends
- Profitability analysis across time

#### 📦 Product-Level Analysis
- Sales and profit by **Category** and **Sub-Category**
- Identification of:
  - Best-selling products
  - Loss-making sub-categories

#### 🌍 Regional & Segment Analysis
- Sales and profit comparison across regions
- Performance of different customer segments (Consumer, Corporate, Home Office)

#### 💸 Discount Impact Analysis
- Relationship between discount levels and profit
- Identification of discount ranges that negatively impact profitability

#### 🌍 State Analysis
- Top 10 and worse 10 performing states by profit

### 4️⃣ Data Visualization
- Bar charts for category and sub-category analysis
- Line plots for sales trends over time
- Horizontal bar charts for state performance analysis by profit
- Scatter plot for discount level correlation with sales and profit
- Heatmaps/correlation matrix for key numerical features and comparative bar plots for regional performance
- Clear labeling and legends for business readability

---

## 📊 Key Insights

- Certain **sub-categories generate high sales but low or negative profit**, indicating pricing or discount issues.
- Regions show significant variation in profitability despite similar sales volumes.
- **High discounts often correlate with reduced profit**, suggesting the need for optimized discount strategies.
- A small subset of products contributes disproportionately to overall revenue.

---

## 💡 Business Recommendations

Based on the analysis:
- Review discount strategies for low-profit sub-categories
- Focus marketing efforts on high-margin products
- Reassess regional strategies where sales are high but profits are low
- Use profitability, not just sales volume, as a key performance metric

---

## 🚀 How to Run the Project

### Clone the Repository
```bash
git clone https://github.com/your-username/superstore-sales-analysis.git
cd superstore-sales-analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Jupyter Notebook

```bash
jupyter notebook superstore_analysis.ipynb
```

---

## 🔮 Future Improvements

* Build an interactive dashboard using Power BI or Tableau

* Apply predictive modeling to forecast future sales

* Perform customer segmentation using clustering techniques

* Automate reporting with scheduled data refreshes

---

## 👨<200d>💻 Author

Developed by [Gabriel Omeke]
📧 Contact: [gabrielomeke92@gmail.com](mailto:gabrielomeke92@gmail.com)
🔗 GitHub: [github.com/gabbyomekz](https://github.com/gabbyomekz)

