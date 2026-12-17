# 🛍️ Customer Segmentation and Retention Analysis using RFM & Cohort Analysis

> An end-to-end customer analytics project using Python to measure customer value, segment purchasing behavior, and understand customer retention over time through RFM analysis, monthly cohort analysis, and K-Means clustering.

---

## 📌 Project Overview

This project analyzes the **Online Retail** transaction dataset to understand how customers purchase and how their activity changes over time.

The notebook performs data cleaning and preprocessing, creates monthly customer cohorts, calculates retention rates, and builds customer-level Recency, Frequency, and Monetary (RFM) metrics. It then segments customers using percentile-based RFM scores and applies K-Means clustering to identify groups with similar purchasing behavior.

The analysis is intended to help businesses identify valuable customers, recognize customers with weaker engagement, and evaluate retention trends across customer acquisition months.

---

## 🎯 Project Objectives

The main objectives are to:

- Load, inspect, clean, and prepare retail transaction data.
- Perform exploratory analysis of customer purchasing behavior.
- Assign customers to monthly acquisition cohorts.
- Calculate monthly cohort activity and customer retention rates.
- Calculate customer-level Recency, Frequency, and Monetary metrics.
- Create percentile-based RFM scores and Gold, Silver, and Bronze groups.
- Apply K-Means clustering to discover data-driven customer groups.
- Visualize cohort retention and RFM segment characteristics.
- Translate the analysis into actionable business recommendations.

---

## 📂 Dataset Information

### Dataset

**Filename expected by the notebook:** `Online Retail.xlsx`

The notebook uses the Online Retail transaction dataset. It contains invoice-level product transactions from an online retail business.

**Analysis period in the notebook:** 1 December 2010 to 9 December 2011.

### Dataset Features

| Feature | Description |
|---|---|
| `InvoiceNo` | Invoice or transaction identifier |
| `StockCode` | Product/item code |
| `Description` | Product description |
| `Quantity` | Number of units purchased |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Price per unit |
| `CustomerID` | Customer identifier |
| `Country` | Customer's country |

> Place `Online Retail.xlsx` in the project root directory, because the notebook reads it using `pd.read_excel('./Online Retail.xlsx')`.

---

## 🛠️ Technologies Used

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning, grouping, aggregation, and analysis |
| NumPy | Numerical operations and logarithmic transformation |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and heatmaps |
| Scikit-learn | Standardization and K-Means clustering |
| Jupyter Notebook | Interactive analysis environment |
| openpyxl | Excel file support for Pandas |

---

## 🔄 Project Workflow

```text
Data Loading
     ↓
Data Understanding and EDA
     ↓
Data Cleaning and Preprocessing
     ↓
Monthly Cohort Assignment
     ↓
Cohort Retention Calculation
     ↓
RFM Metric Calculation
     ↓
RFM Scoring and Customer Segmentation
     ↓
Log Transformation and Standardization
     ↓
K-Means Clustering
     ↓
Visualization and Business Insights
```

---

## 🧹 Data Preprocessing

The notebook applies the following cleaning steps:

1. Loads the Excel dataset into a Pandas DataFrame.
2. Inspects the first records, data types, dataset structure, and descriptive statistics.
3. Checks missing values.
4. Removes records with missing `CustomerID`, because customer-level cohort and RFM analysis requires a customer identifier.
5. Checks duplicate rows and removes duplicate transactions.
6. Removes records where `Quantity` is zero or negative.
7. Removes records where `UnitPrice` is zero or negative.

### Cleaning Results

The notebook's displayed outputs show:

| Stage | Number of records |
|---|---:|
| Original dataset | 541,909 |
| After removing rows without `CustomerID` and duplicate rows | 401,604 |
| After filtering to positive `Quantity` and `UnitPrice` | 392,692 |

The original data contained 135,080 missing `CustomerID` values, 1,454 missing `Description` values, and 5,225 duplicate rows. Rows with missing customer IDs were removed; the remaining missing descriptions did not prevent the customer-level analysis. Duplicate rows were removed before filtering invalid quantity and price values.

---

## ⚙️ Cohort Analysis

Cohort analysis groups customers by the month of their first recorded purchase and tracks their activity in subsequent months.

### Cohort Features

The notebook creates the following fields:

- **InvoiceMonth:** The first day of the month in which an invoice occurred.
- **CohortMonth:** The first purchase month for each customer.
- **CohortIndex:** The customer's month number relative to their first purchase. The first purchase month is index 1.

### Cohort Calculation

1. Convert each transaction's invoice date to its month.
2. Find each customer's earliest invoice month to assign their cohort.
3. Calculate the month difference between the invoice month and cohort month.
4. Count unique active customers for each `CohortMonth` and `CohortIndex`.
5. Pivot the counts into a cohort table.

### Retention Rate

For each cohort, the notebook divides the number of active customers in each period by the number of customers in that cohort's first period:

```text
Retention Rate (%) =
    Active customers in cohort period
    --------------------------------- × 100
       Customers in cohort month
```

The resulting retention table is visualized as a heatmap. The notebook also calculates and visualizes average quantity per cohort and cohort period.

### Cohort Findings

The cohort table shows that customer activity declines after the first month for many cohorts, although some later periods show increases. For example, the December 2010 cohort has 885 customers in its first month and 324 in its second month, corresponding to approximately **36.6% second-month retention**. The January 2011 cohort has approximately **22.1%** second-month retention (92 of 417 customers).

Retention values should be compared across equivalent cohort ages. Later cohorts have fewer observed months because the dataset ends on 9 December 2011; blank future periods are not zero retention.

---

## 📊 RFM Analysis

RFM stands for **Recency, Frequency, and Monetary Value**. It summarizes customer purchasing behavior using three customer-level measures.

| Metric | Meaning | Interpretation |
|---|---|---|
| Recency (R) | Days since the customer's most recent purchase | Lower is better |
| Frequency (F) | Number of transaction rows associated with the customer in the notebook | Higher is better |
| Monetary Value (M) | Total transaction value (`Quantity × UnitPrice`) for the customer | Higher is better |

### RFM Calculation

1. Calculate `TotalSum` for each transaction:

   `TotalSum = Quantity × UnitPrice`

2. Set the snapshot date to one day after the latest invoice date in the dataset.
3. Group transactions by `CustomerID`.
4. Calculate:
   - `Recency`: days between the snapshot date and the customer's latest invoice date.
   - `Frequency`: count of transaction rows (`InvoiceNo` values) in the customer's records.
   - `MonetaryValue`: sum of `TotalSum`.

> **Metric interpretation:** In this notebook, Frequency is calculated using a row count of `InvoiceNo`, not a distinct count of invoice numbers. It should therefore be interpreted as transaction-line frequency unless the implementation is changed to count unique invoices.

### RFM Scoring and Segmentation

The notebook uses quartile-based scoring:

- Recency is scored in reverse order: more recent customers receive a higher score.
- Frequency and Monetary Value are scored in ascending order: higher values receive higher scores.
- Each metric receives a score from 1 to 4.
- The three scores are combined into an `RFM_Score` by summing R, F, and M.
- The three individual scores are also combined into an `RFM_Segment` code.

The notebook then assigns broad customer groups:

| Segment | Rule in notebook | General profile |
|---|---|---|
| Gold | RFM score > 9 | Recent, frequent, and/or high-spending customers |
| Silver | RFM score > 5 and ≤ 9 | Mid-range customer value and engagement |
| Bronze | RFM score ≤ 5 | Lower engagement and/or lower customer value |

These are the labels implemented in the notebook. More detailed labels such as **Champions** or **At Risk** are not explicitly assigned in the current code.

---

## 🤖 K-Means Customer Clustering

In addition to percentile-based RFM groups, the notebook uses K-Means to find customer groups based on similarity across the three RFM metrics.

### Clustering Workflow

1. Select `Recency`, `Frequency`, and `MonetaryValue`.
2. Apply a natural logarithm transformation to reduce skewness.
3. Standardize the transformed values with Scikit-learn's `StandardScaler`.
4. Calculate K-Means inertia for cluster counts from 1 through 7.
5. Inspect the elbow plot and select **3 clusters**.
6. Fit K-Means with `n_clusters=3` and `random_state=1`.
7. Compare average RFM values and cluster sizes.

### Cluster Results

The notebook's displayed cluster summary is:

| K-Means cluster | Average Recency (days) | Average Frequency | Average Monetary Value | Customers |
|---:|---:|---:|---:|---:|
| 0 | 69 | 66 | 1,183 | 1,850 |
| 1 | 13 | 262 | 6,610 | 945 |
| 2 | 170 | 15 | 294 | 1,543 |

**Interpretation:**

- **Cluster 1:** Most recently active and highest-frequency/highest-spending group; a strong high-value customer group.
- **Cluster 0:** Intermediate group with moderate recency, frequency, and spending.
- **Cluster 2:** Least recently active group with the lowest average frequency and monetary value.

Cluster numbers are algorithmic labels, not ranked customer categories. Their meaning comes from comparing their RFM averages.

---

## 📈 Results and Key Insights

The notebook's outputs provide the following findings:

- The cleaned transaction table contains **392,692 records**.
- The RFM table contains **4,338 customers**.
- The broad RFM segmentation contains:
  - **Gold:** 1,263 customers
  - **Silver:** 1,788 customers
  - **Bronze:** 1,287 customers
- Gold customers have an average recency of about **20.1 days**, average frequency of **225.6**, and average monetary value of **5,246.8**.
- Silver customers have an average recency of about **72.0 days**, average frequency of **49.4**, and average monetary value of **1,072.4**.
- Bronze customers have an average recency of about **192.2 days**, average frequency of **15.1**, and average monetary value of **266.5**.
- K-Means independently identifies a high-value group of 945 customers (Cluster 1) with average recency of 13 days, frequency of 262, and monetary value of 6,610.
- Cohort retention varies by acquisition month. The December 2010 cohort retains approximately 36.6% of customers into its second month, while the January 2011 cohort retains approximately 22.1%.

Monetary values are expressed in the dataset's transaction currency; the notebook does not explicitly document a currency conversion step.

---

## 📷 Project Visualizations

The notebook generates the following visualizations:

1. **Cohort Retention Heatmap** — shows the percentage of each acquisition cohort that remains active in later months.
2. **Average Quantity by Cohort Heatmap** — compares average quantity across cohort age.
3. **RFM Distribution Plots** — displays the distributions of Recency, Frequency, and Monetary Value.
4. **Log-Transformed RFM Distributions** — shows the distributions after logarithmic transformation.
5. **K-Means Elbow Plot** — compares cluster count with inertia to support the choice of three clusters.
6. **RFM Snake Plot** — compares normalized RFM characteristics across broad RFM segments and K-Means clusters.
7. **RFM Relative-Importance Heatmaps** — compares cluster and segment averages with the overall customer population.

If you publish chart images separately, save them in a `screenshots/` folder and add Markdown image references here, for example:

```markdown
![Cohort retention heatmap](screenshots/cohort_retention_heatmap.png)
```

---

## 💼 Business Applications and Recommendations

The analysis can support practical customer relationship and marketing decisions:

- **Reward high-value customers:** Offer loyalty benefits, early access, or personalized offers to customers in the Gold segment and high-value K-Means cluster.
- **Re-engage less active customers:** Use targeted reminders, win-back campaigns, or carefully tested incentives for Bronze customers and customers with high recency values.
- **Improve early retention:** Investigate the customer experience after the first purchase, especially for cohorts with a sharp decline in second-month activity.
- **Compare acquisition periods:** Review retention at the same cohort age to understand whether changes in campaigns, products, or onboarding are associated with stronger customer retention.
- **Personalize campaigns:** Use RFM groups to tailor communication frequency and offers rather than sending identical campaigns to every customer.
- **Monitor customer value over time:** Recalculate RFM metrics periodically to identify customers moving between segments.

---

## ⚠️ Limitations and Considerations

- The analysis covers the dataset period from December 2010 to December 2011; it does not represent current customer behavior.
- Missing `CustomerID` rows are excluded, so transactions without an identified customer are not included in customer-level results.
- Negative and zero quantities and non-positive unit prices are filtered out. This removes returns/cancellations and zero-priced records from the analysis, which may affect net-sales interpretation.
- Frequency is implemented as a transaction-row count rather than a distinct invoice count.
- The snapshot date is based on the last invoice date plus one day, not the current date.
- The broad Gold/Silver/Bronze thresholds are simple score rules and may not reflect every business's definition of customer value.
- K-Means results depend on preprocessing, scaling, and the selected number of clusters.
- The notebook uses `seaborn.distplot`, which is deprecated in recent Seaborn versions; `histplot` or `displot` can be used when updating the notebook.
- No marketing campaign, customer acquisition channel, product margin, or customer demographic data is incorporated.

---

## 🚀 Future Improvements

- Calculate Frequency using distinct invoice numbers if invoice-level purchase frequency is the intended business metric.
- Handle returns and cancellations separately rather than simply excluding negative quantities.
- Add more interpretable lifecycle labels such as Champions, Loyal Customers, Potential Loyalists, and At Risk using clearly documented business rules.
- Evaluate cluster quality with metrics such as the silhouette score in addition to the elbow method.
- Add customer tenure and product/category-level analysis.
- Compare cohort retention by country, product category, or acquisition source where those fields are available.
- Automate periodic RFM refreshes and cohort reporting.
- Build an interactive dashboard using Streamlit, Power BI, or Tableau.

---

## 📁 Project Structure

A suggested repository layout is:

```text
RFM_Cohort_Customer_Analysis/
│
├── cohort-analysis-customer-segmentation-with-rfm.ipynb
├── Online Retail.xlsx
├── README.md
├── requirements.txt
├── screenshots/
│   ├── cohort_retention_heatmap.png
│   ├── average_quantity_cohort_heatmap.png
│   ├── rfm_distributions.png
│   ├── kmeans_elbow_plot.png
│   └── rfm_snake_plot.png
└── .gitignore
```

The `screenshots/` files are optional exports from notebook charts. The dataset is required to rerun the notebook and is not included automatically with this README.

---

## ▶️ Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/<your-github-username>/RFM_Cohort_Customer_Analysis.git
```

### 2. Navigate to the project directory

```bash
cd RFM_Cohort_Customer_Analysis
```

### 3. Install dependencies

Create a `requirements.txt` file with:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
openpyxl
jupyter
```

Then run:

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place `Online Retail.xlsx` in the project root directory.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `cohort-analysis-customer-segmentation-with-rfm.ipynb` and run the cells in order.

---

## 📚 Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Customer Analytics
- Cohort Analysis
- Retention Rate Calculation
- RFM Metric Engineering
- Customer Segmentation
- Data Visualization
- Log Transformation and Feature Scaling
- K-Means Clustering
- Business Insight Generation

---

## ✅ Conclusion

This project demonstrates how transaction data can be transformed into useful customer insights through cohort analysis, RFM scoring, and K-Means clustering.

Cohort analysis highlights how customer activity changes after the first purchase, while RFM metrics summarize how recently and frequently customers purchase and how much they spend. Combining rule-based RFM segments with K-Means clustering provides complementary ways to understand customer value and behavior.

These outputs can help businesses prioritize high-value customers, design targeted re-engagement campaigns, and monitor retention patterns to support more informed customer-retention decisions.
