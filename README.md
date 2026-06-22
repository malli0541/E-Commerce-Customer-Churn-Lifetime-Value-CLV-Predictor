# 🛒 E-Commerce Customer Churn \& Lifetime Value (CLV) Predictor

!\[Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python\&logoColor=white)
!\[Scikit-learn](https://img.shields.io/badge/Scikit--learn-RandomForest-orange?logo=scikit-learn\&logoColor=white)
!\[HuggingFace](https://img.shields.io/badge/Dataset-HuggingFace-yellow?logo=huggingface\&logoColor=black)
!\[Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-F2C811?logo=powerbi\&logoColor=black)
!\[Status](https://img.shields.io/badge/Status-Completed-brightgreen)

\---

## 📌 Project Overview

This project analyzes an e-commerce orders dataset to:

* Understand **revenue trends** across time, categories, segments, and channels
* Build **RFM (Recency, Frequency, Monetary)** customer profiles
* Predict **customer churn** using a Random Forest Classifier
* Export structured data for **Power BI dashboards**

The pipeline goes from raw transaction data all the way to a trained ML model and business-ready CSV exports — covering the full data science workflow.

\---

## 🗂️ Dataset

* **Source:** [`millat/e-commerce-orders`](https://huggingface.co/datasets/millat/e-commerce-orders) on HuggingFace
* **Loaded via:** `datasets` library (HuggingFace Hub)
* **Key columns:** `order\_id`, `customer\_id`, `order\_date`, `shipping\_date`, `price`, `quantity`, `category`, `customer\_segment`, `payment\_method`, `device\_type`, `channel`, `delivery\_status`

\---

## ⚙️ Tech Stack

|Tool|Purpose|
|-|-|
|Python|Core language|
|Pandas|Data wrangling \& feature engineering|
|NumPy|Numerical operations|
|Matplotlib \& Seaborn|Data visualization|
|Scikit-learn|ML model (Random Forest), train-test split, evaluation|
|HuggingFace `datasets`|Dataset loading|
|Google Colab|Development environment|
|Power BI|Business dashboard (via exported CSVs)|

\---

## 🔁 Project Workflow

```
Raw Dataset
    │
    ▼
1. Data Loading \& Exploration (EDA)
    │
    ▼
2. Feature Engineering
    │
    ▼
3. Revenue Analysis (by month, category, segment, payment, device, channel)
    │
    ▼
4. Customer-Level Aggregation + RFM Features
    │
    ▼
5. Churn Label Creation (Recency > 90 days → Churned)
    │
    ▼
6. Random Forest Churn Prediction
    │
    ▼
7. Model Evaluation + Feature Importance
    │
    ▼
8. CSV Export → Power BI Dashboard
```

\---

## 📊 Key Steps

### 1\. EDA

* Checked shape, null values, dtypes, and summary statistics
* Converted `order\_date` and `shipping\_date` from object to datetime

### 2\. Feature Engineering

* Extracted `year`, `month`, `day\_of\_week` from order date
* Calculated `shipping\_days` = `shipping\_date` − `order\_date`
* Computed `revenue` = `price × quantity`

### 3\. Revenue Analysis

Aggregated revenue across:

* Monthly trends (line chart)
* Product category (bar chart)
* Customer segment
* Payment method
* Device type
* Sales channel
* Delivery status

### 4\. Customer Aggregation

Built a `customer\_df` with:

* `total\_orders`, `total\_spend`, `total\_quantity`
* `avg\_shipping\_days`, `last\_order\_date`

### 5\. RFM Analysis

* **Recency** — Days since last order (from snapshot date = max order date)
* **Frequency** — Total number of orders
* **Monetary** — Total revenue generated

### 6\. Churn Definition \& Labeling

```python
customer\_df\['churn'] = (customer\_df\['recency'] > 90).astype(int)
```

Customers inactive for more than 90 days are labelled as **churned (1)**.

### 7\. Model Training — Random Forest Classifier

```
Features: total\_orders, total\_spend, total\_quantity, recency
Target:   churn (0 = Active, 1 = Churned)
Split:    80% Train / 20% Test (Stratified)
Model:    RandomForestClassifier(n\_estimators=200, random\_state=42)
```

### 8\. Evaluation

* Classification Report (Precision, Recall, F1-Score)
* Confusion Matrix
* Accuracy Score
* Feature Importance Bar Chart

\---

## 📤 Power BI Exports

Three CSVs are exported for Power BI dashboard building:

|File|Contents|
|-|-|
|`transactions\_dashboard.csv`|Full transaction-level data|
|`customer\_dashboard.csv`|Customer-level aggregated analytics|
|`forecast\_dashboard.csv`|Daily revenue data (for forecasting)|

\---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)

1. Upload the notebook to [Google Colab](https://colab.research.google.com)
2. Run all cells — the dataset loads directly from HuggingFace
3. Download exported CSVs via the last cell

### Option 2: Local

```bash
# Clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn datasets

# Open the notebook
jupyter notebook E\_Commerce\_Customer\_Churn\_\_\_Lifetime\_Value\_\_CLV\_\_Predictor.ipynb
```

> \*\*Note:\*\* Remove the `from google.colab import files` block if running locally.

\---

## 📁 Repository Structure

```
├── E\_Commerce\_Customer\_Churn\_\_\_Lifetime\_Value\_\_CLV\_\_Predictor.ipynb
├── transactions\_dashboard.csv      # Generated after running
├── customer\_dashboard.csv          # Generated after running
├── forecast\_dashboard.csv          # Generated after running
└── README.md
```

\---

## 🙋 Author

**Mallikarjuna Challa**
B.Tech Computer Science Engineering | VBIT, Hyderabad
Aspiring Data Scientist

www.linkedin.com/in/challanagamallikarjunarao
https://github.com/malli0541/E-Commerce-Customer-Churn-Lifetime-Value-CLV-Predictor

