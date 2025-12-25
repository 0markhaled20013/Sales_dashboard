# 📊 E-commerce Sales & Customer Analytics

An end-to-end data analysis project focusing on E-commerce transaction data. This project involves data cleaning, exploratory data analysis (EDA), customer segmentation, and actionable business insights regarding order cancellations and payment behavior.

## 📝 Project Overview

In the competitive E-commerce landscape, understanding customer behavior and operational bottlenecks is crucial. This project analyzes a dataset of **286,000+ orders** to identify patterns in sales, customer demographics, and order fulfillment.

**Key Objectives:**
* Clean and preprocess raw sales data containing PII (Personally Identifiable Information).
* Analyze sales trends and customer distribution.
* Investigate the root causes of high order cancellation rates.
* Segment customers to improve marketing strategies.

## 📂 Dataset

The dataset used is `sales_06_FY2020-21.csv`, covering the fiscal year 2020-2021.
LINK: https://www.kaggle.com/datasets/miketaylor123/sales-data
* **Rows:** ~286,000
* **Key Features:** Order Status, SKU, Category, Payment Method, Customer Demographics (Age, Gender, Region), and Transaction details (Qty, Price, Discount).

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Libraries:**
    * `pandas` (Data Manipulation & Cleaning)
    * `matplotlib` & `seaborn` (Data Visualization)
    * `numpy` (Numerical Operations)
* **Tools:** Jupyter Notebook / Google Colab

## 🔍 Key Steps & Workflow

1.  **Data Loading & Inspection:**
    * Handled mixed data types and parsed dates (`order_date`, `Customer Since`).
2.  **Data Cleaning:**
    * **Privacy Protection:** Dropped PII columns such as `SSN`, `Phone No.`, `Full Name`, and `Email` to ensure ethical data usage.
    * **Feature Engineering:** Calculated total transaction values and standardized numerical formats.
3.  **Exploratory Data Analysis (EDA):**
    * Visualized outliers in quantity and price.
    * Analyzed order status distribution.
4.  **Customer Segmentation:**
    * Grouped customers based on purchasing behavior (Frequency, Monetary Value) and demographics.

## 💡 Key Insights

* **Cancellation Rates:** The "Entertainment" and "Others" categories suffer from significantly higher cancellation rates (~37-47%) compared to other categories.
* **Payment Methods:** Orders paid via **"jazzvoucher"** and **"bankalfalah"** have alarming cancellation rates (>60%), whereas "COD" (Cash on Delivery) is much more stable.
* **Regional Trends:** The **Northeast** and **Midwest** regions show slightly higher cancellation probabilities than the South and West.

## 📊 Visualizations

*Please refer to the `images/` folder for full-size dashboards.*

* **Sales Overview:** Tracking revenue trends over the fiscal year.
* **Customer Demographics:** Breakdown by gender, age, and region.
* **Order Analysis:** Detailed split of Complete vs. Canceled vs. Refunded orders.

## 🚀 How to Run

1.  Clone the repository:
    ```bash
    git clone [https://github.com/0markhaled20013/Sales_dashboard.git](https://github.com/0markhaled20013/Sales_dashboard.git)
    ```
2.  Install dependencies:
    ```bash
    pip install pandas seaborn matplotlib
    ```
3.  Open the notebook:
    ```bash
    jupyter notebook salesFinal.ipynb
    ```

## 📬 Contact

**Omar Khaled **
* **LinkedIn:** [Omar Khaled Fayez](https://www.linkedin.com/in/omar-khaled-fayez/)
* **Portfolio:** [My Portfolio](https://0markhaled20013.github.io/My-portfolio/index.html)
* **Email:** omarkhaledfayez123@gmail.com

---
*This project was completed as part of the Data Analysis track at the National Telecommunication Institute (NTI).*