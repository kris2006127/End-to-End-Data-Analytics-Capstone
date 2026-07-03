#  End-to-End-Data-Analytics-Capstone using Sample Superstore Dataset

##  Project Overview

This project performs an Exploratory Data Analysis (EDA) on the Sample Superstore dataset to uncover sales trends, profitability, and regional performance. The analysis focuses on identifying key business metrics, visualizing insights, and providing actionable recommendations for improving sales performance.

---

##  Objectives

- Load and inspect the sales dataset
- Clean and preprocess the data
- Analyze sales and profit performance
- Compute important business KPIs
- Identify top-performing regions and categories
- Study the impact of discounts on profit
- Visualize business trends
- Export cleaned dataset and KPI summary

---

##  Dataset

**Dataset:** Sample Superstore

### Features

- Ship Mode
- Segment
- Country
- City
- State
- Postal Code
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

##  Project Workflow

### 1. Data Loading
- Import dataset
- Inspect shape and structure
- Review data types

### 2. Data Cleaning
- Check missing values
- Remove duplicate records
- Standardize column names

### 3. KPI Analysis
- Total Revenue
- Total Profit
- Average Sales
- Average Profit
- Total Quantity Sold

### 4. Sales Analysis
- Sales by Region
- Sales by State
- Sales by Category
- Sales by Sub-Category
- Sales by Customer Segment

### 5. Profit Analysis
- Profit by Region
- Profit by Category
- Top Profitable States
- Least Profitable States

### 6. Statistical Analysis
- Correlation Matrix
- Correlation Heatmap
- Pairplot of Numeric Features

### 7. Business Insights
- Performance evaluation
- Profitability analysis
- Discount impact
- Regional comparison
- Recommendations

---

##  Visualizations

- Sales by Region
- Sales by State
- Sales by Category
- Top Sub-Categories
- Profit by Region
- Profit by Category
- Discount vs Sales
- Correlation Heatmap
- Pairplot

---

##  Key Performance Indicators (KPIs)

-  Total Revenue
-  Total Profit
-  Total Quantity Sold
-  Average Sales
-  Average Profit

---

## Key Insights

- Technology and Office Supplies contribute significantly to total sales.
- Sales performance varies across regions, highlighting opportunities for regional growth.
- Some states generate high revenue but relatively low profit, indicating potential pricing or cost challenges.
- Excessive discounts can reduce profitability and should be reviewed carefully.
- Customer segments exhibit different purchasing patterns, enabling targeted marketing strategies.

---

## Business Recommendations

- Increase inventory for high-performing product categories.
- Focus marketing campaigns on top-performing regions.
- Reevaluate discount strategies to improve profitability.
- Monitor underperforming states and implement corrective actions.
- Strengthen customer loyalty initiatives for valuable customer segments.

---

## Project Structure

```
Sales-Performance-Analysis/
│
├── SampleSuperstore.csv
├── SampleSuperstore_Cleaned.csv
├── Sales_KPI_Summary.csv
├── Sales_Analysis.ipynb
├── README.md
├── requirements.txt
├── LICENSE
│
└── charts/
    ├── sales_by_region.png
    ├── sales_by_category.png
    ├── top_states.png
    ├── profit_by_region.png
    ├── heatmap.png
    └── pairplot.png
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/sales-performance-analysis.git
```

Navigate to the project folder:

```bash
cd sales-performance-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Sales_Analysis.ipynb
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
jupyter
```

Install them using:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

##  Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Business KPI Analysis
- Data Visualization
- Statistical Analysis
- Correlation Analysis
- Business Reporting
- Python Programming
- Pandas & NumPy
- Jupyter Notebook

---

##  License

This project is licensed under the MIT License.

---

##  Author

g v grisha
