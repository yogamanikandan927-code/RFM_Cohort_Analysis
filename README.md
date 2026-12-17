# 📊 Customer Segmentation using RFM and Cohort Analysis

> An end-to-end customer analytics project that studies online retail purchasing behaviour using Cohort Analysis, Recency-Frequency-Monetary (RFM) Analysis, and K-Means Clustering. The project explores customer retention, purchasing patterns, customer value, and data-driven customer segments.

---

# 📌 Project Overview

This project analyzes online retail transaction data to understand how customers purchase over time and how they can be grouped according to their purchasing behaviour.

Cohort Analysis is used to track customer retention based on the month of a customer's first purchase. RFM Analysis measures each customer's recency, frequency, and monetary value. K-Means Clustering is then applied to the RFM variables to discover groups of customers with similar characteristics.

The notebook also includes exploratory data analysis and visualizations such as best-selling products, cohort retention heatmaps, customer segment distributions, RFM snake plots, and cluster heatmaps.

---

# 🎯 Project Objectives

The primary objectives of this project are:

- Load and clean online retail transaction data.
- Explore the structure and quality of the dataset.
- Identify the top 10 best-selling products.
- Group customers into monthly cohorts.
- Calculate and visualize customer retention rates.
- Analyze monthly customer acquisition.
- Examine average quantity purchased by cohort.
- Calculate Recency, Frequency, and Monetary (RFM) metrics.
- Assign RFM scores and customer segments.
- Apply K-Means clustering to customer RFM data.
- Visualize and compare customer groups.
- Generate insights that can support customer-retention and marketing strategies.

---

# 📂 Dataset Information

### Dataset

**Filename:** `Online Retail.xlsx`

The dataset contains online retail transaction records. Each row represents a transaction line containing product, quantity, price, invoice, customer, and date information.

### Dataset Features

| Feature | Description |
|---|---|
| `InvoiceNo` | Invoice or transaction number |
| `StockCode` | Product code |
| `Description` | Product description |
| `Quantity` | Number of units purchased |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Price per unit |
| `CustomerID` | Unique customer identifier |
| `Country` | Customer's country |

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Data scaling and K-Means clustering |
| Jupyter Notebook | Project development |

---

# 🔄 Project Workflow

```text
Data Collection
      ↓
Data Understanding
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Cohort Analysis
      ↓
Customer Retention Analysis
      ↓
RFM Metric Calculation
      ↓
RFM Scoring and Segmentation
      ↓
Data Transformation and Scaling
      ↓
K-Means Clustering
      ↓
Cluster Visualization
      ↓
Insights and Conclusion
```

---

# 🧹 Data Preprocessing

The following data preparation steps are performed in the notebook:

- Load the Excel dataset into a Pandas DataFrame.
- Inspect the first records and dataset information.
- Check missing values.
- Remove records with missing `CustomerID`.
- Check and remove duplicate records.
- Examine descriptive statistics.
- Keep records where `Quantity` is greater than zero.
- Keep records where `UnitPrice` is greater than zero.
- Calculate transaction value using `Quantity × UnitPrice`.

### Data Quality Note

Records with missing customer IDs are removed because customer-level cohort and RFM analysis requires customer identifiers. Duplicate records are also removed. Transactions with non-positive quantities or unit prices are excluded from the analysis. In retail data, negative quantities may represent returns or cancellations, so this filtering choice should be considered when interpreting the results.

---

# 📊 Exploratory Data Analysis (EDA)

Exploratory analysis is used to understand the transaction data and customer purchasing patterns.

The notebook includes:

- Dataset structure and data type inspection.
- Missing-value and duplicate checks.
- Descriptive statistics.
- Top 10 best-selling products by total quantity sold.

---

# 👥 Cohort Analysis

Cohort Analysis groups customers according to the month in which they made their first purchase. Their activity is then tracked across subsequent months.

### Cohort Features

| Feature | Description |
|---|---|
| `InvoiceMonth` | Month in which an invoice was generated |
| `CohortMonth` | Month of the customer's first purchase |
| `CohortIndex` | Number of months since the customer's first purchase |

### Cohort Analysis Steps

- Identify each customer's first purchase month.
- Assign each transaction to a customer cohort.
- Calculate the number of active customers in each cohort and month.
- Build a cohort retention table.
- Calculate retention rates relative to each cohort's initial customer count.
- Visualize retention rates using a heatmap.
- Analyze the number of customers acquired in each month.
- Compare average quantity purchased across cohorts.

### Customer Retention

The retention heatmap displays the percentage of customers from each cohort who returned and made purchases in later months. It helps identify how customer activity changes over time.

---

# 📷 Project Visualizations

The following visualizations are included in the project's `outputs/` folder.

## 1. Top 10 Best-Selling Products

Displays the products with the highest total quantity sold.

![Top 10 Best-Selling Products](outputs/top10_best_selling_products.png)

---

## 2. Cohort Retention Rates

Shows the percentage of customers from each cohort who made purchases in subsequent months.

![Cohort Retention Rates](outputs/retention_rates.png)

---

## 3. Monthly Customer Acquisition

Displays the number of new customers acquired in each cohort month.

![Monthly Customer Acquisition](outputs/monthly_customer_acquisition.png)

---

## 4. Average Quantity for Each Cohort

Compares the average quantity purchased by customers across cohort months.

![Average Quantity for Each Cohort](outputs/avg_quantity_for_each_cohort.png)

---

## 5. Customer Distribution by RFM Segment

Shows how customers are distributed across the rule-based RFM customer segments.

![Customer Distribution by RFM Segment](outputs/customer_distribution_by_RFM_segment.png)

---

## 6. RFM Snake Plot

Compares the normalized RFM characteristics of the customer groups.

![RFM Snake Plot](outputs/snake_plot_of_RFM.png)

---

## 7. RFM Heatmap

Visualizes the relative importance of RFM metrics across customer segments and clusters.

![RFM Heatmap](outputs/heatmap_of_RFM.png)

---

# 📈 RFM Analysis

RFM Analysis is a customer segmentation technique based on three purchasing dimensions.

| Metric | Meaning | Interpretation |
|---|---|---|
| **Recency (R)** | Days since the customer's most recent purchase | A lower value means the customer purchased more recently |
| **Frequency (F)** | Number of invoices or purchases made by the customer | A higher value indicates more frequent purchasing |
| **Monetary (M)** | Total amount spent by the customer | A higher value indicates greater customer spending |

### RFM Calculation

The notebook calculates:

- **Recency:** Difference in days between the analysis snapshot date and the customer's latest invoice date.
- **Frequency:** Count of invoice records for each customer, as calculated in the notebook.
- **Monetary Value:** Sum of `Quantity × UnitPrice` for each customer.

### RFM Scoring

Customers are assigned quartile-based scores for Recency, Frequency, and Monetary Value.

- Recency scoring is reversed so that more recent customers receive higher scores.
- Frequency scoring gives higher scores to customers with more purchases.
- Monetary scoring gives higher scores to customers who spend more.

The scores are combined into an `RFM_Segment` and an overall `RFM_Score`.

### Customer Segmentation

The notebook includes broad customer categories:

- Gold
- Silver
- Bronze

It also includes a more detailed rule-based segmentation:

- Champions
- Loyal Customers
- New Customers
- At Risk
- Lost Customers
- Hibernating
- Big Spenders
- Potential Loyalists

These detailed labels are heuristic categories based on the conditions defined in the notebook.

---

# 🤖 K-Means Clustering

K-Means Clustering is used to group customers with similar RFM characteristics.

### Clustering Workflow

- Select Recency, Frequency, and Monetary Value.
- Examine the distributions of the RFM variables.
- Apply a logarithmic transformation to reduce skewness.
- Standardize the transformed variables using `StandardScaler`.
- Use the Elbow Method to inspect potential cluster counts.
- Fit a K-Means model with **3 clusters**.
- Add cluster labels to the customer data.
- Compare cluster characteristics using summary tables, snake plots, and heatmaps.

### Cluster Visualization

The RFM snake plot compares the relative RFM profile of each cluster. The heatmaps help show how cluster-level RFM characteristics differ from the overall customer averages.

---

# 🔍 Results and Key Insights

The notebook provides several ways to interpret customer behaviour:

- Cohort retention analysis shows how customer activity changes after the first purchase.
- Monthly acquisition analysis identifies how many new customers enter the dataset in each cohort month.
- Average quantity analysis compares purchasing volume across cohorts.
- RFM scores distinguish customers according to purchase recency, frequency, and spending.
- Rule-based RFM segments provide interpretable customer groups.
- K-Means clustering offers an additional data-driven view of customer similarities.
- Snake plots and heatmaps make it easier to compare the RFM profiles of segments and clusters.

The notebook should be rerun to obtain the exact numerical values for the current dataset and execution environment. No fixed business-performance result is claimed in this README.

---

# 💼 Business Applications

The analysis can support:

- Customer retention campaigns.
- Customer loyalty programs.
- Targeted marketing campaigns.
- Identification of high-value customers.
- Re-engagement campaigns for inactive customers.
- Customer purchasing behaviour analysis.
- Product and sales strategy development.
- Data-driven customer relationship management.

---

# ⚠️ Limitations

- The analysis depends on the transaction records and time period available in the dataset.
- Customers without a `CustomerID` cannot be included in customer-level segmentation.
- Filtering non-positive quantities excludes return or cancellation records from the analysis.
- RFM scores depend on the selected quartile-based scoring method.
- Rule-based customer labels depend on the thresholds defined in the notebook.
- K-Means results depend on preprocessing choices, the selected number of clusters, and model initialization.
- Cohorts formed more recently have less follow-up time, so their retention patterns should be compared carefully.
- Customer segments indicate patterns in the available data; they do not explain the causes of customer behaviour.

---

# 🚀 Future Improvements

Potential enhancements include:

- Analyze returns and cancellations separately.
- Compare different RFM scoring approaches.
- Experiment with different numbers of clusters.
- Evaluate clustering quality using Silhouette Score and other suitable metrics.
- Profile each cluster with additional customer and product information.
- Add customer lifetime value analysis.
- Calculate revenue per active customer for each cohort period.
- Build an interactive dashboard using Power BI, Tableau, or Streamlit.
- Develop automated customer segmentation and reporting.

---

# 📁 Project Structure

```text
RFM_Cohort_Analysis/
│
├── cohort-analysis-customer-segmentation-with-rfm.ipynb
├── Online Retail.xlsx
├── README.md
│
└── outputs/
    ├── avg_quantity_for_each_cohort.png
    ├── customer_distribution_by_RFM_segment.png
    ├── heatmap_of_RFM.png
    ├── monthly_customer_acquisition.png
    ├── retention_rates.png
    ├── snake_plot_of_RFM.png
    └── top10_best_selling_products.png
```

The image filenames in the `outputs/` folder should match the filenames used in the Markdown image references above. If your saved files have different extensions or capitalization, update the corresponding image paths in this README.

---

# ▶️ Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
cohort-analysis-customer-segmentation-with-rfm.ipynb
```

Make sure `Online Retail.xlsx` is available at the file path specified in the notebook, then run all cells from top to bottom to reproduce the analysis and visualizations.

---

# 📚 Skills Demonstrated

- Python Programming
- Data Cleaning
- Data Manipulation with Pandas
- Exploratory Data Analysis
- Data Visualization
- Cohort Analysis
- Customer Retention Analysis
- RFM Analysis
- Customer Segmentation
- Data Transformation
- Feature Scaling
- K-Means Clustering
- Elbow Method
- Business Insight Generation

---

# ✅ Conclusion

This project demonstrates how online retail transaction data can be used to understand customer purchasing behaviour and support customer segmentation.

Cohort Analysis provides a view of customer retention over time, RFM Analysis identifies customers based on recency, purchase frequency, and monetary value, and K-Means Clustering groups customers with similar RFM profiles.

Together, these techniques provide useful insights for customer retention, loyalty programs, targeted marketing, and data-driven business decisions.
