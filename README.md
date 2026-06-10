# end-to-end-data-analysis-project-python

# Amazon Sales Data Analysis Project

## 📌 Project Overview
This repository features an end-to-end data analysis project focused on cleaning, transforming, and exploring a comprehensive Amazon sales dataset using Python and **Pandas**. The project processes raw, unstructured e-commerce data to uncover consumer purchasing patterns, track sales performance, evaluate user engagement, and derive data-driven insights for business optimization.

The entire workflow is built programmatically inside a Jupyter Notebook environment, focusing on transforming messy, real-world data into structured business metrics that drive decision-making.

---

## 🎯 Project Objectives
* **Data Quality Assurance:** Build a robust preprocessing pipeline to clean corrupt, missing, or incomplete e-commerce transaction records.
* **Customer Behavior Mapping:** Identify trends in consumer purchasing habits, product review ratings, and seasonal demand fluctuations.
* **Operational Performance:** Segment sales metrics by category, timeline, and pricing structures to pinpoint the primary drivers of revenue.

---

## 🛠️ Tech Stack & Core Libraries
* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / VS Code

---

## 📊 Detailed Analytical Workflow

### 1. Advanced Data Cleaning & Preprocessing
* **Handling Incomplete Records:** Managed null and missing values using statistical imputation (replacing numerical values with median/mode) or targeted removal based on data context to prevent statistical bias.
* **Data Type Correction & Text Parsing:** Cleaned and standardized numeric fields by stripping localized currency symbols (e.g., `$` or `₹`) and commas, converting strings to floats.
* **DateTime Optimization:** Parsed raw string objects into proper Pandas `datetime64` formats to establish a reliable time-series foundation.
* **Feature Engineering:** Extracted structural time dimensions such as *Order Month*, *Order Year*, *Day of the Week*, and *Financial Quarter* to enable deep temporal trend analysis.
* **Outlier Detection:** Utilized statistical bounds (such as Interquartile Range) to isolate anomalous data points in pricing and quantity variables that could otherwise skew aggregate findings.

### 2. Univariate Analysis
* Analyzed the frequency distribution and central tendencies of individual variables (such as unit prices, order quantities, and product review ratings) using summary statistics (`.describe()`, `.value_counts()`).
* Evaluated data skewness and frequency distributions to understand the volume of common vs. premium product sales.

### 3. Bivariate Analysis
* Evaluated relationships between two specific dimensions to test key business hypotheses.
* Examined how product pricing scales against user ratings to determine if premium-priced products yield higher customer satisfaction.
* Analyzed the correlation between promotional discount percentages and total order volume to measure promotional efficiency.
* Grouped sales volume by product category using `.groupby()` to rank high-demand product segments.

### 4. Multivariate Analysis & Advanced Pivot Tables
* Employed advanced multi-dimensional analysis to cross-examine complex combinations of features simultaneously (e.g., *Product Category* vs. *Timeline* vs. *Revenue*).
* Utilized **Pandas Pivot Tables** (`pd.pivot_table()`) and multi-index aggregations to compute complex business matrices, mapping out total sales and average discounts across multi-tiered product segments at once.
* Built correlation heatmaps using Seaborn to identify hidden linear relationships between continuous variables like price, rating, review count, and final sales numbers.

---

## 📈 Business Insights & Key Takeaways
* **Seasonal Demand Spikes:** Time-series feature extraction revealed an aggressive increase in order volumes during specific months, aligning with major festival seasons and promotional shopping events.
* **Discount Elasticity:** Multivariate pivot tables demonstrated that while high discounts drive massive order volumes in specific sub-categories, they heavily degrade profit margins, indicating a need for optimized pricing strategies.
* **Rating vs. Sales Volume:** Bivariate analysis indicated that products maintaining a customer rating between 4.0 and 4.5 contribute to the bulk of repeatable sales volume, proving user validation directly impacts ongoing market demand.
