

---

# Claims & Policyholder Risk Analysis Dashboard

## 📖 Overview

The **Claims & Policyholder Risk Analysis Dashboard** is an interactive BI tool designed to analyze **insurance claims**, assess **policyholder risk**, and monitor **claims adjustment trends**.
It enables insurance analysts, risk managers, and business teams to:

* Identify **high-risk policyholders**
* Track **claim severity distribution**
* Evaluate **claims adjustment impacts**
* Segment insights by **region, policy type, marital status, and lead source**

---

## 🎯 Purpose

This dashboard provides a **data-driven approach** to:

1. **Risk Assessment** – Classify policyholders into Low, Medium, and High claim severity groups.
2. **Claims Performance Tracking** – Monitor total claims, claim frequency, and average claim amounts.
3. **Operational Insights** – Understand which policy types, regions, or demographic segments contribute most to claims.
4. **Decision Support** – Aid in premium adjustment, risk mitigation, and targeted customer engagement.

---

## 📊 Data Source

* Dataset: **synthetic\_insurance\_data**
* Key Columns:

  * `Claims_Frequency` – Number of claims filed per policyholder.
  * `Claims_Severity` – Categorized as Low, Medium, High.
  * `Claims_Adjustment` – Adjusted claim amount after settlements.
  * `Region` – Urban, Suburban, Rural.
  * `Policy_Type` – Full Coverage, Liability-Only.
  * `Age` – Policyholder age.
  * `Marital_Status` – Married, Single, Divorced, Widowed.
  * `Source_of_Lead` – Agent, Online, Referral.

---

## 🔹 Key Metrics (KPIs)

1. **Total Claims**

   ```DAX
   Total_Claims = SUM('synthetic_insurance_data'[Claims_Frequency])
   ```

   Displays the total number of claims filed.

2. **Average Claims per Policyholder**

   ```DAX
   Avg_Claims = AVERAGE('synthetic_insurance_data'[Claims_Frequency])
   ```

3. **Total Claims Adjustment**

   ```DAX
   Total_Claims_Adjusted = SUM('synthetic_insurance_data'[Claims_Adjustment])
   ```

4. **Average Claim Amount**

   ```DAX
   Avg_Claim_Amount = 
       DIVIDE(
           SUM('synthetic_insurance_data'[Claims_Adjustment]),
           SUM('synthetic_insurance_data'[Claims_Frequency]),
           0
       )
   ```

---

## 📈 Visual Components

### **1. KPI Cards**

* **Total Claims**: Overall number of claims.
* **Average Claims per Policyholder**: Mean claims frequency.
* **Total Claims Adjustment**: Sum of adjusted claims.
* **Average Claim Amount**: Average payout per claim.
* **Count of Records**: Total dataset records.

---

### **2. Claim Severity Analysis**

* **Bar Chart – Count of Records by Claims Severity**
  Shows distribution of Low, Medium, and High severity claims.

* **Claim Severity by Region (Stacked Area Chart)**
  Highlights regional differences in claim severity.

---

### **3. Regional Distribution**

* **Pie Chart – Count of Records by Region**
  Shows the share of claims across Urban, Suburban, and Rural areas.

* **Scatter Plot – Claims Frequency by Region**
  Plots frequency vs. count of records, indicating regional claim trends.

---

### **4. Demographics**

* **Histogram – Count of Records by Age and Claim Severity**
  Shows age-based claim severity distribution.

---

### **5. Interactive Filters**

* **Policy Type** – Full Coverage / Liability Only
* **Region** – Rural / Suburban / Urban
* **Marital Status** – Divorced / Single / Married / Widowed
* **Source of Lead** – Agent / Online / Referral

These slicers dynamically update the entire dashboard for focused analysis.

---


## Screenshots


<img width="1119" height="629" alt="Screenshot 2025-08-13 033608" src="https://github.com/user-attachments/assets/a4183290-636c-41bd-92e3-6d634118b5f7" />

<img width="1118" height="626" alt="Screenshot 2025-08-13 033554" src="https://github.com/user-attachments/assets/fff08d18-c84b-47a8-ae0a-8ddc94a487da" />

<img width="1128" height="633" alt="Screenshot 2025-08-13 033734" src="https://github.com/user-attachments/assets/f73e17fc-af40-4a15-8a5c-813b8a5cd2b5" />



---

## ⚙️ How to Use

1. **Select Filters** – Choose a region, policy type, or demographic filter to drill down into claims data.
2. **Analyze KPIs** – Observe changes in Total Claims, Average Claim Amount, and Severity Distribution.
3. **Compare Trends** – Use the visuals to identify patterns in claims frequency and adjustments.
4. **Identify Risk Segments** – Target high-claim regions or demographics for further investigation.

---

## 📌 Insights You Can Derive

* **High-Risk Segments** – Age groups or regions with high claim severity.
* **Policy Type Impact** – Differences in claim frequency between Full Coverage and Liability Only.
* **Claims Adjustment Trends** – How adjustments vary by region or severity.
* **Lead Source Quality** – Which lead sources bring in higher or lower risk customers.

---

## 🚀 Potential Enhancements

* Add **Time-Series Trend Analysis** for claims over months/years.
* Include **Premium vs. Claim Ratio** for profitability insights.
* Integrate **Predictive Models** to forecast high-risk policyholders.

---

## 📄 File Information

* **Created with**: Power BI
* **Dataset**: Synthetic insurance data
* **Author**: Sai Sriram Kamineni
* **Last Updated**: August 2025



