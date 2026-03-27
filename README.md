
# 📊 PRISM INSURANCE ANALYTICS DASHBOARD

## 📌 Project Overview

This project presents a **comprehensive Insurance Analytics Dashboard** built using **Power BI** to analyze policy, claims, customer demographics, and financial metrics.

The dashboard provides actionable insights into:

- Premium collection
- Claim distribution
- Policy activity status
- Customer segmentation

It is designed to help insurance companies make **data-driven decisions** and improve operational efficiency.

---

## 🎯 Objectives

- Analyze **insurance policies and claims data**
- Identify **active vs inactive policies**
- Understand **customer demographics (Age & Gender)**
- Track **claim trends and financial performance**
- Build an **interactive dashboard for business insights**

---

## 🗂️ Dataset Information

The dataset used in this project contains:

- Policy Number
- Customer ID
- Gender
- Age
- Policy Type (Auto, Health, Travel, Life, Home)
- Premium Amount
- Coverage Amount
- Claim Amount
- Claim Status (Pending, Settled, Rejected)
- Policy End Date

---

# 🧹 Data Cleaning & Transformation

Data preprocessing was performed in **Power Query Editor**:

## ✔️ Steps Performed:

- Removed unnecessary columns
- Changed data types for accuracy
- Handled missing/null values
- Created new calculated columns

## 🔹 1. Active / Inactive Policy Column

A conditional column was created based on policy end date:

```
= Table.AddColumn(#"Changed Type", "Active/Inactive", 
each if [PolicyEndDate] <= #date(2024, 12, 10) 
then "Inactive" else "Active")
```
👉 Purpose:  
* To classify policies based on expiration status
---

## 🔹 2. Age Group Classification

Customers were segmented into age groups:

```
= Table.AddColumn(#"dbo_InsuranceData+(2)", "AgeGroup", 
each if [Age] <= 24 then "Young Adults" 
else if [Age] <= 60 then "Adults" 
else "Elder")
```
👉 Purpose:
* Helps analyze claim trends across different age categories

**etc.**

---
## 📐 Data Modeling
- Single dataset used
- Relationships handled within the dataset
- Optimized for reporting and fast performance
---
## 📊 DAX Measures Used

Key measures created using DAX:
```
Total Premium Amount = SUM(Insurance[Premium Amount])

Total Coverage Amount = SUM(Insurance[Coverage Amount])

Total Claim Amount = SUM(Insurance[Claim Amount])

Total Policies = COUNT(Insurance[PolicyNumber])
```
---

# 📈 Dashboard Features
## 📸 Dashboard Preview
![Dashboard Screenshot](https://github.com/rohitvirdi5rv-crypto/Insurance_Dashboard/blob/cf0a7be5a7fc82e9bc5a8a93981fa23737b6703e/Dashboard_Image/Insurance%20Dashboard.png)

---

## 🔹 KPI Cards
- Total Premium Amount → 5.98M
- Total Coverage Amount → 600.55M
- Total Claim Amount → 16.91M
---
## 🔹 Filters (Slicers)
- Policy Number
- laim Number
- Customer ID

👉 Enables dynamic data exploration
---

## 🔹 Visualizations

**📌 Premium Amount by Policy Type**
- Travel, Health, Auto, Life, Home
- Helps identify top revenue-generating policy types
##


**📌 Active vs Inactive Policies**
- Donut Chart showing:
- Active Policies (~58%)
- Inactive Policies (~42%)

##

**📌 Claim Count by Status**
- Categories:
  - Rejected
  - Settled
  - Pending

##

**📌 Claim Amount by Age Group**
- Adults → Highest claim amount
- Elder → Moderate
- Young Adults → Lowest

##

**📌 Gender Distribution**

- Female: 5001
- Male: 5003

##

**📌 Detailed Table**
- Policy Type vs:
  - Pending Claims
  - Rejected Claims
  - Settled Claims

---

## 🎨 Dashboard Design
- Dark theme UI for better visualization
- Clean and modern layout
- Interactive charts and slicers
- Business-focused insights

---

## 🛠️ Tools & Technologies
- **Power BI Desktop**
- **Power Query Editor**
- **DAX (Data Analysis Expressions)**
- CSV Dataset

---

## 🚀 Key Insights
- Travel insurance generates the highest premium
- Majority of policies are still active
- Adults contribute the highest claim amount
- Claim rejection rate is significant → needs investigation

---

## 📌 How to Use
- Download the .pbix file
- Open in Power BI Desktop
- Explore dashboard using filters
- Modify visuals or dataset if needed

---

## 👨‍💻 Author

**Rohit Virdi**  
🎓 BCA + MCA  
💼 Aspiring Data Analyst / Data Scientist  
📊 Passionate about Data Analytics & Visualization

---
## ⭐ Support

If you found this helpful:

* ⭐ Star the repo
* 🍴 Fork it
* 📢 Share it
---
## 📬 Contact

Open to opportunities in:

* Data Analytics
* Data Science
* Business Intelligence

---

✨ This project demonstrates how raw data is transformed into actionable insights using Power BI, combining data analytics, and visualization into one complete solution.

---