# 📈 Customer Lifetime Value (CLV) Prediction

## 🚀 Project Overview

This project analyzes transactional data from an online retailer to calculate and predict Customer Lifetime Value (CLV). The primary goal is to identify the most valuable customers, enabling the business to create targeted marketing and retention strategies. The entire analysis is conducted in a Jupyter Notebook, leveraging Python libraries for data manipulation and predictive modeling.

---

## 💼 Business Problem

In e-commerce, not all customers are created equal. Understanding which customers are likely to bring the most value in the future is critical for sustainable growth. This project answers the key business question: **"How can we forecast the future revenue from each customer based on their past purchasing behavior?"**

By predicting CLV, a business can:
* Optimize marketing spend by focusing on high-value segments.
* Develop personalized retention campaigns for customers at risk of churning.
* Improve overall profitability by nurturing its most valuable customer relationships.

---

## 📊 Dataset

The project uses the **Online Retail II UCI dataset**, which contains real-world transaction data from a UK-based online retailer between 2009 and 2011.

* **Source:** [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
* **Size:** Over 1,000,000 transactions.
* **Key Attributes:** `InvoiceNo`, `StockCode`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

---

## 🛠️ Methodology

The project follows a structured data science workflow:

1.  **Data Cleaning:**
    * Loaded the dataset and handled missing `CustomerID`s.
    * Removed returns (transactions with negative quantities) and invalid data (e.g., zero price).
    * Ensured correct data types for dates and numerical fields.

2.  **RFM Analysis (Feature Engineering):**
    * Calculated **Recency**, **Frequency**, and **Monetary** (RFM) values for each customer to quantify their historical transaction behavior.
    * Segmented customers into categories (e.g., "Best Customers", "At-Risk") based on their RFM scores.

3.  **Predictive Modeling:**
    * Utilized the **`lifetimes`** library, an industry-standard tool for CLV calculation.
    * Fitted a **Beta-Geometric/Negative Binomial Distribution (BG/NBD)** model to predict the number of future transactions.
    * Fitted a **Gamma-Gamma model** to predict the monetary value of those future transactions.
    * Combined these models to forecast the expected CLV for each customer over the next 90 days.

---

## 📈 Key Findings

The model successfully predicts the 90-day CLV, identifying a cohort of high-value customers. For example, the top 5 customers identified by the model are:

| CustomerID | Predicted 90-Day CLV |
| :--------- | :------------------- |
| 16446      | $86,904.57           |
| 18102      | $67,142.50           |
| 14646      | $57,810.62           |
| 17450      | $37,020.18           |
| 14096      | $35,633.95           |

These insights allow the marketing team to focus retention efforts and VIP perks on customers who are most likely to provide significant future revenue.

---

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)<YOUR-GITHUB-USERNAME>/clv-prediction.git
    cd clv-prediction
    ```

2.  **Install the required libraries:**
    ```bash
    pip install pandas lifetimes jupyterlab
    ```

3.  **Run the Jupyter Notebook:**
    ```bash
    jupyter lab
    ```
    Then, open the `.ipynb` file to view and run the analysis.