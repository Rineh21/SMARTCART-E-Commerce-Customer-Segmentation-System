# 🛒 SMARTCART-E-Commerce-Customer-Segmentation-System

## 📌 Project Overview

SmartCart is a **customer segmentation and exploratory data analysis project** built using Python. The goal of this project is to analyze customer demographics and purchasing behavior, clean and preprocess the data, and segment customers into meaningful groups using **K-Means clustering**. These insights can help businesses improve **targeted marketing, customer retention, and sales strategies**.

---

## 📂 Dataset

**File:** `smartcart_customers.csv`

The dataset contains **customer demographic details, purchasing history, and campaign responses**.

### 🔑 Key Features

* **Demographics:** Education, Marital Status, Income, Year of Birth
* **Household Info:** Kidhome, Teenhome
* **Customer Activity:**

  * Spending on products (Wine, Meat, Fish, Fruits, Sweets, Gold)
  * Purchase channels (Web, Store, Catalog)
  * Deal purchases & website visits
* **Customer Engagement:**

  * Recency
  * Complaint status
  * Marketing campaign response

Total features: **22 columns**

---

## 🧪 Notebook Workflow

**File:** `SmartCart.ipynb`

The notebook follows a structured **end-to-end data science workflow**:

### 1️⃣ Data Loading & Inspection

* Load CSV using Pandas
* Check shape, data types, and summary statistics

### 2️⃣ Data Preprocessing

* Handle missing values (especially `Income`)
* Convert date columns (`Dt_Customer`)
* Remove unnecessary columns (IDs)
* Encode categorical variables
* Feature scaling using StandardScaler

### 3️⃣ Exploratory Data Analysis (EDA)

* Distribution analysis of income and spending
* Correlation heatmaps
* Customer behavior visualizations using Matplotlib & Seaborn

### 4️⃣ Dimensionality Reduction

* Applied **PCA (Principal Component Analysis)** to reduce dimensionality
* Improved clustering performance and visualization

### 5️⃣ Customer Segmentation (Clustering)

* **Elbow Method (WCSS)** to find optimal clusters
* **Silhouette Score** to validate clustering quality
* Final model: **K-Means with 4 clusters**

### 6️⃣ Cluster Analysis

* Assign cluster labels to customers
* Analyze spending patterns and behavior per cluster
* Interpret business meaning of each customer segment

---

## 📊 Key Results

* Customers successfully segmented into **4 distinct clusters**
* Each cluster shows unique:

  * Spending behavior
  * Purchase frequency
  * Engagement level
* These segments can be used for:

  * Personalized marketing
  * Loyalty programs
  * Churn reduction strategies

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:**

  * pandas, numpy
  * matplotlib, seaborn
  * scikit-learn
  * kneed

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone <repo-url>
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed
```

3. Open Jupyter Notebook

```bash
jupyter notebook SmartCart.ipynb
```

---

## 📌 Future Improvements

* Add churn prediction model
* Deploy clustering results using Streamlit
* Automate customer segment reporting
* Add business KPIs per cluster

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

---

## 📧 Contact

**Author:** Rinesh Chanana
If you found this project useful, feel free to ⭐ the repository!

