# 🏥 SURGICAL SITE INFECTION DATA ANALYSIS

## 📌 Project Overview

Surgical Site Infections (SSI) are a major healthcare concern that can affect patient safety, hospital performance, and surgical outcomes.

This project analyzes Surgical Site Infection data across hospitals in California from **2021 to 2023**. The dataset contains information on hospital facilities, operative procedures, infections reported, infections predicted, Standardized Infection Ratio (SIR), hospital risk adjustment, counties, and SIR confidence interval categories.

The analysis uses **Microsoft Excel and Power BI** to identify patterns in infection outcomes across different years, hospital types, operative procedures, facilities, risk categories, and counties.

The primary goal is to uncover meaningful patterns, highlight areas with higher infection burdens, and provide actionable insights that can support infection prevention and data-driven decision-making within hospitals.

---

## 🎯 Project Objectives

The analysis was designed to:

- Examine Surgical Site Infection trends from 2021 to 2023.
- Analyze changes in Standardized Infection Ratio (SIR) over time.
- Identify hospital facility types with the highest infection burden.
- Determine which operative procedures have the highest reported infections and SIR values.
- Identify hospitals and counties with high infection and SIR totals.
- Compare infection outcomes across hospital risk adjustment categories.
- Highlight areas that may require stronger infection prevention and monitoring.
- Provide data-driven recommendations for improving SSI surveillance and prevention.

---

## 🛠️ Tools and Technologies Used

- **Microsoft Excel** – Initial data preparation and cleaning
- **Power Query** – Data transformation and preparation
- **Power BI** – Data modeling, analysis, and dashboard visualization

---

## 📂 Dataset Description

The Surgical Site Infection dataset contains hospital-level information covering **2021, 2022, and 2023**.

The dataset is structured around a central fact table supported by **10 dimension tables** covering different aspects of hospital and infection data.

Key variables include:

- Year
- County
- HAI Type
- Operative Procedures
- Facility ID
- Facility Name
- Facility Type
- Hospital Risk Adjustment
- Procedure Count
- Infections Reported
- Infections Predicted
- Standardized Infection Ratio (SIR)
- SIR 95% Confidence Interval – Upper and Lower Limits
- SIR Confidence Interval Category

The data provides a basis for evaluating infection patterns across hospitals, procedures, geographic areas, and risk categories.

---

## 🔄 Data Transformation & Modeling

Data preparation was performed using **Microsoft Excel and Power Query in Power BI**.

Key transformation activities included:

1. Appending the 2021, 2022, and 2023 datasets into a combined dataset.
2. Creating a new **Facility Key** to improve consistency and uniqueness across years.
3. Filling missing values using appropriate standardized formulas.
4. Grouping SIR, Infections Predicted, Infections Reported, and Risk Adjustment fields into useful categories.
5. Standardizing inconsistent date formats.
6. Validating relationships between tables and resolving referential integrity issues.
7. Converting fields to appropriate data types.
8. Renaming tables and columns using clear and descriptive labels.
9. Documenting the cleaning and transformation process for transparency and future updates.

### Data Model

The model consists of a central **Surgical Site Infections Fact Table** connected to dimension tables covering:

- Facility
- Date
- County
- Operative Procedures
- Procedure Count
- Risk Adjustment
- SIR Category
- SIR Confidence Interval
- Infections Reported
- Infections Predicted

The relationships between these tables support efficient analysis and interactive dashboard reporting.

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Value |
| --- | ---: |
| Total SIR | 14.45K |
| Facilities with SIR > 1 | 77% |
| Infection Rate | 0.57 |
| Total Infections Reported | ≈11,000 |
| Excess Infections | ≈2,138 |

The **Standardized Infection Ratio (SIR)** compares the number of infections reported with the number of infections predicted based on risk-adjusted expectations. An SIR greater than 1 indicates that more infections occurred than expected.

---

## 🔎 Key Insights

### 1. Reported Infections Are Rising

Reported infections increased from **3,417 in 2021 to 3,742 in 2023**, even though the overall SIR showed a gradual decline.

### 2. Major Teaching Hospitals Carry the Highest Burden

Major teaching hospitals recorded **7,095 reported infections** and a total SIR of **7,153**, making them the largest contributors among facility types.

### 3. Gastrointestinal Procedures Show High Infection Burdens

**Colon surgery** recorded the highest number of reported infections at **2,090**, followed by **small bowel surgery at 1,254** and **spinal fusion at 913**.

### 4. Acute Care Hospitals Dominate Infection Totals

Acute care hospitals recorded **10,808 reported infections** and a total SIR of **17,044**, substantially higher than critical access hospitals.

### 5. Urban Counties Report the Highest Infection Totals

**Los Angeles County** recorded the highest reported infections at **2,347**, followed by **San Diego at 1,216** and **Orange at 1,000**.

### 6. Infection Patterns Differ Across Procedures and Hospital Types

Procedures involving gastrointestinal surgery and implants consistently showed high infection burdens, while pediatric and critical access hospitals recorded much lower totals, partly reflecting differences in surgical volume and case complexity.

---

## 💡 Actionable Recommendations

1. **Strengthen SSI prevention protocols for colon and small bowel surgeries** by reinforcing sterilization, pre-operative preparation, and appropriate antibiotic practices.

2. **Deploy real-time infection monitoring dashboards in major teaching hospitals** to track procedure-level trends and identify sudden increases in infections.

3. **Develop facility-specific SIR benchmarks** so hospitals can be evaluated against appropriate standards based on their facility and risk characteristics.

4. **Prioritize infection prevention resources in high-burden counties** such as Los Angeles, San Diego, and Orange, where reported infection totals are highest.

5. **Strengthen SSI prevention for implant-based procedures** such as spinal fusion, hip prosthesis, and knee prosthesis through specialized prevention and post-operative monitoring.

6. **Audit counties reporting zero or very few infections** to verify reporting completeness and ensure that low figures accurately reflect infection activity.

7. **Standardize surgical preparation practices** for high-risk gastrointestinal and implant-based procedures, including appropriate bowel preparation, skin antisepsis, and antibiotic timing.

8. **Improve transparency around SSI performance** by making infection outcomes by facility and procedure more accessible for monitoring, benchmarking, and informed decision-making.

---

## 📈 Dashboard Preview

### Executive Overview

![Executive Overview](./images/dashboard-overview.png)

### Detailed Analysis

![Detailed Analysis](./images/dashboard-analysis.png)

### Trend Analysis

![Trend Analysis](./images/dashboard-trends.png)

> Replace the image paths above with the actual dashboard screenshot filenames in the repository.

---

## 📖 Medium Article

**[Read the full project documentation on Medium](https://medium.com/@nebeolisamiracle99/surgical-site-infections-data-analysis-30da736bd31c)**

---

## 👩‍💻 Author

### Nebeolisa Miracle

**Data Analyst | Data Analytics Tutor | Problem Solver**

### Connect With Me

- LinkedIn: [Nebeolisa Miracle](PASTE-LINK-HERE)
- Medium: [Nebeolisa Miracle](https://medium.com/@nebeolisamiracle99)
- GitHub: [Nebeolisa-Miracle](https://github.com/Nebeolisa-Miracle)

---

## ⭐ Closing

> ⭐ If you found this project insightful, feel free to explore the repository and connect with me for collaboration or professional opportunities.