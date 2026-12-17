# RFM and Cohort Analysis for Customer Segmentation

## Project Overview

This project analyzes an online retail transaction dataset using **Cohort Analysis**, **RFM (Recency, Frequency, Monetary) Analysis**, and **K-Means Clustering**.

The goal is to understand customer purchasing behaviour, measure customer retention over time, identify valuable customer groups, and explore patterns that can support customer-retention and marketing decisions.

## Project Objectives

- Clean and prepare the online retail transaction data.
- Identify monthly customer cohorts based on each customer's first purchase.
- Calculate and visualize customer retention rates.
- Examine monthly customer acquisition and average quantity purchased by cohort.
- Calculate Recency, Frequency, and Monetary (RFM) metrics for each customer.
- Group customers into RFM score segments, including Gold, Silver, and Bronze.
- Create additional customer labels such as Champions, Loyal Customers, New Customers, At Risk, Lost Customers, Hibernating, Big Spenders, and Potential Loyalists.
- Apply K-Means clustering to the RFM metrics and compare the resulting clusters.

## Dataset

The notebook loads the dataset from:

```text
Online Retail.xlsx
```

Place this Excel file in the project directory, or update the file path in the notebook if it is stored elsewhere.

The notebook uses these transaction fields:

- `InvoiceNo` — invoice or transaction identifier.
- `StockCode` — product code.
- `Description` — product description.
- `Quantity` — quantity purchased.
- `InvoiceDate` — date and time of the transaction.
- `UnitPrice` — price per unit.
- `CustomerID` — customer identifier.
- `Country` — customer's country.

## Data Preparation

The notebook performs the following cleaning steps:

1. Inspects the dataset and its columns.
2. Removes records with a missing `CustomerID`.
3. Removes duplicate records.
4. Keeps records where `Quantity` is greater than zero.
5. Keeps records where `UnitPrice` is greater than zero.
6. Checks the resulting dataset shape and descriptive statistics.

**Data note:** Filtering out non-positive quantities and prices excludes those records from the subsequent analysis. In retail datasets, negative quantities can represent returns or cancellations, so this choice should be considered when interpreting sales results.

## Analysis and Methods

### 1. Exploratory Data Analysis

The notebook inspects the data structure, missing values, duplicates, and descriptive statistics. It also identifies the **Top 10 Best-Selling Products** by total quantity sold.

### 2. Cohort Analysis

Customers are grouped into monthly cohorts according to the month of their first purchase.

The notebook creates:

- `InvoiceMonth` — the month of each transaction.
- `CohortMonth` — the month of the customer's first purchase.
- `CohortIndex` — the number of months since the customer's first purchase, starting at 1.

It then calculates monthly active customers for each cohort and builds a retention table. The retention heatmap shows the proportion of each cohort that made a purchase in later months.

Additional cohort views include:

- Monthly customer acquisition.
- Average quantity purchased for each cohort and cohort month.

### 3. RFM Analysis

RFM analysis evaluates customers using three measures:

- **Recency:** Number of days since the customer's most recent purchase, relative to the notebook's snapshot date.
- **Frequency:** Number of transaction records counted for the customer in the notebook.
- **Monetary Value:** Total transaction value, calculated as `Quantity × UnitPrice`, summed for each customer.

The notebook assigns quartile-based scores:

- Recency is scored in reverse order, so more recent customers receive a higher score.
- Frequency and Monetary Value are scored in ascending order, so higher values receive higher scores.

The three scores are combined into an `RFM_Segment` and an overall `RFM_Score`. Customers are also grouped into broad **Gold**, **Silver**, and **Bronze** categories.

The notebook includes a further rule-based segmentation with labels such as Champions, Loyal Customers, New Customers, At Risk, Lost Customers, Hibernating, Big Spenders, and Potential Loyalists. These labels are heuristic categories based on the rules in the notebook, rather than universal definitions.

### 4. K-Means Clustering

The notebook uses the Recency, Frequency, and Monetary Value variables for clustering.

The preprocessing workflow is:

1. Apply a logarithmic transformation to reduce skewness.
2. Standardize the transformed variables using `StandardScaler`.
3. Use an elbow plot to inspect the within-cluster sum of squares (inertia) for different cluster counts.
4. Fit a K-Means model with **3 clusters**.
5. Compare cluster averages and visualize the clusters using RFM snake plots and heatmaps.

## Visualizations

The project includes visualizations for:

- Top 10 best-selling products.
- Cohort retention rates.
- Monthly customer acquisition.
- Average quantity for each cohort.
- Customer distribution by RFM segment.
- RFM snake plots.
- Relative importance of RFM attributes across K-Means clusters and RFM segments.

The accompanying `outputs/` folder contains the visualization images shown in the project screenshot, including:

- `top10_best_selling_products`
- `retention_rates`
- `monthly_customer_acquisition`
- `avg_quantity_for_each_cohort`
- `customer_distribution_by_RFM_segment`
- `snake_plot_of_RFM`
- `heatmap_of_RFM`

Image file extensions may depend on how the plots were saved.

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- openpyxl (for reading Excel files through pandas)

## How to Run the Project

1. Download or clone this project repository.
2. Ensure `Online Retail.xlsx` is in the project folder, or edit the input path in the notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
   ```

4. Open the notebook:

   ```bash
   jupyter notebook
   ```

5. Run the cells in order from top to bottom.

## Project Structure

```text
RFM_Cohort_Analysis/
│
├── cohort-analysis-customer-segmentation-with-rfm.ipynb
├── Online Retail.xlsx
├── README.md
│
└── outputs/
    ├── avg_quantity_for_each_cohort
    ├── customer_distribution_by_RFM_segment
    ├── heatmap_of_RFM
    ├── monthly_customer_acquisition
    ├── retention_rates
    ├── snake_plot_of_RFM
    └── top10_best_selling_products
```

The filenames above describe the output images shown in the supplied screenshot; keep their actual extensions when adding them to the repository.

## Key Takeaways

This project demonstrates how transaction-level retail data can be transformed into customer-level insights. Cohort analysis helps examine retention patterns over time, RFM analysis helps distinguish customers by purchasing behaviour and value, and K-Means provides an additional data-driven way to explore customer groups.

The results can help inform customer engagement, retention, and segmentation strategies. Any business action should also consider the dataset's time period, the treatment of returns/cancellations, and the limitations of the scoring and clustering choices.
