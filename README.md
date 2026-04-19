# 📊 Loan Default Risk Analysis (EDA)

## 📌 Problem Statement

Financial institutions face a major challenge in deciding whether to approve or reject loan applications due to insufficient or unreliable credit history.

Approving a risky applicant can lead to financial loss, while rejecting a reliable applicant results in lost business opportunities.

This project uses Exploratory Data Analysis (EDA) to identify patterns that indicate whether a client is likely to default on a loan.

---

## 🎯 Business Objective

The goal of this project is to:

* Identify key factors (driver variables) that influence loan default
* Help companies:

  * Approve loans for reliable applicants
  * Reject or adjust loans for risky applicants
  * Minimize financial loss
* Improve risk assessment strategies

---

## 📂 Dataset Description

The dataset consists of 3 files:

1. **application_data.csv**

   * Contains client details at the time of loan application
   * Includes target variable (payment difficulties)

2. **previous_application.csv**

   * Information about previous loan applications
   * Status: Approved / Cancelled / Refused / Unused

3. **columns_description.csv**

   * Data dictionary explaining each variable

---

## ⚙️ Approach

### 1. Data Cleaning

* Handling missing values:

  * Removed columns with high missing percentage
  * Imputed values where necessary

### 2. Outlier Detection

* Identified extreme values using:

  * Box plots
  * Statistical methods

### 3. Data Imbalance Analysis

* Checked imbalance in target variable:

  * Clients with payment difficulties vs others
* Used percentage-based visualization

### 4. Exploratory Data Analysis (EDA)

* **Univariate Analysis**

  * Distribution of individual variables

* **Segmented Univariate Analysis**

  * Analysis grouped by target variable

* **Bivariate Analysis**

  * Relationship between variables and loan default

### 5. Correlation Analysis

* Found Top 10 correlated variables
* Segmented data based on target variable
* Identified patterns influencing default

---

## 📊 Key Insights

* Certain demographic and financial variables strongly influence default risk
* High correlation found among income, credit amount, and loan status
* Data imbalance affects model interpretation and must be handled carefully

---

## 📈 Visualizations Used

* Histograms
* Box plots
* Bar charts
* Heatmaps
* Count plots

(All visualizations are implemented in Python)

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📎 Project Structure

📁 Loan-Default-EDA
│-- 📄 README.md
│-- 📄 EDA.ipynb
│-- 📁 dataset/
│   ├── application_data.csv
│   ├── previous_application.csv
│   └── columns_description.csv
│-- 📄 presentation.pdf

---

## 🚀 How to Run

1. Clone the repository:
   git clone https://github.com/your-username/loan-default-eda.git

2. Install dependencies:
   pip install pandas numpy matplotlib seaborn

3. Open Jupyter Notebook:
   jupyter notebook

---

## 📌 Results

* Identified high-risk applicant profiles
* Derived actionable insights for:

  * Loan approval decisions
  * Interest rate adjustments
  * Risk mitigation strategies

---

## 📢 Conclusion

EDA helps uncover hidden patterns in financial data, enabling better decision-making in loan approvals and reducing default risks.

---

## 🤝 Contributing

Feel free to fork this repo and improve the analysis or add machine learning models.

---
## Dataset
Download from here:
https://drive.google.com/drive/folders/1dgJ_UdzySnne-9FrOxV7a7ZuMyOHEeps?usp=drive_link
---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
