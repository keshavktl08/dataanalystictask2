# dataanalystictask2
# 📊 Customer Churn Analysis (SaaS / Subscription Dataset)

## 🚀 Project Overview

This project focuses on analyzing customer churn in a subscription-based business using Python.
The goal is to identify churn patterns, retention drivers, and provide actionable business insights.

---

## 📁 Dataset

The dataset contains customer information such as:

* Customer demographics (gender, senior citizen, partner, dependents)
* Subscription details (contract type, payment method)
* Services used (internet, streaming, security, support)
* Billing information (monthly & total charges)
* Churn status (Yes/No)

---

## 🧹 Data Cleaning

* Converted `TotalCharges` to numeric format
* Handled missing values
* Encoded churn column (Yes → 1, No → 0)
* Removed inconsistent or null records

---

## 📉 Key Analysis Performed

### 🔹 Churn Rate Analysis

* Overall churn rate calculated
* Compared churn across:

  * Contract types
  * Payment methods
  * Internet services

### 🔹 Cohort / Tenure Analysis

* Grouped customers based on tenure
* Identified high churn in early-stage users

### 🔹 Customer Lifetime Value (LTV)

* Estimated LTV using:

  * Monthly charges
  * Customer tenure

### 🔹 Retention Drivers

* Analyzed impact of:

  * TechSupport
  * OnlineSecurity
  * Streaming services

---

## 📊 Key Insights

* Customers on **month-to-month contracts** have the highest churn
* **New customers (low tenure)** are more likely to churn
* Lack of **TechSupport and OnlineSecurity** increases churn risk
* Higher monthly charges slightly increase churn probability
* Long-term contracts improve retention and lifetime value

---

## 💡 Business Recommendations

* Offer discounts for long-term subscriptions
* Improve onboarding experience for new users
* Bundle security and support services
* Target high-risk customers with retention campaigns

---

## 🛠️ Tools & Technologies

* Python 🐍
* Pandas
* NumPy
* Matplotlib

---

## 📌 Conclusion

This analysis helps understand customer behavior and provides actionable insights to reduce churn and improve retention in a SaaS business.

---

## 📎 Author

**Keshav Sharma**
Aspiring Data Analyst | CSE Student | Interested in Full Stack & Data Analytics

---
