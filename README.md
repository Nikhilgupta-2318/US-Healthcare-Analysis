# 🏥 US Healthcare Data Analysis | Microsoft Excel

## 📌 Project Overview

This project presents an end-to-end analysis of US healthcare data using Microsoft Excel. The objective is to transform raw healthcare records into meaningful insights through data cleaning, data transformation, feature engineering, and analytical visualizations.

The analysis explores patient demographics, medical conditions, billing patterns, and monthly hospital admission trends to support data-driven decision-making by healthcare stakeholders.

## 🎯 Project Objectives

- Analyze medical conditions across different patient age groups.
- Identify variations in medical conditions by age and gender.
- Evaluate healthcare billing patterns across multiple dimensions.
- Examine monthly hospital admission trends to understand resource utilization.
- Transform raw healthcare data into structured and meaningful insights.

## 🛠️ Tools & Technologies

- **Microsoft Excel**
- Excel Formulas & Functions
- Data Cleaning & Transformation
- Feature Engineering
- Data Analysis & Visualization
- Statistical Analysis

## 📂 Dataset Overview

The workbook contains **10,000 healthcare records** with information covering:

- Patient demographics
- Age and gender
- Blood type
- Medical conditions
- Admission and discharge dates
- Admission types
- Insurance providers
- Billing amounts
- Medications
- Test results

Patient names, doctor names, hospital names, and room numbers were excluded from the analysis to maintain focus on the key analytical dimensions.

## 🔄 Data Cleaning & Transformation

The raw dataset underwent multiple cleaning and standardization steps to improve data consistency and analytical accuracy.

| Data Field | Data Cleaning / Transformation |
|---|---|
| Age | Corrected invalid value (8I to 81) |
| Gender | Standardized M to Male and removed extra spaces |
| Blood Type | Standardized inconsistent blood group formats |
| Medical Condition | Standardized text using proper case |
| Billing Amount | Corrected invalid characters and standardized decimal precision |
| Missing Billing Amount | Imputed missing values based on medical condition |
| Admission Type | Standardized inconsistent values and removed extra spaces |
| Admission Date | Converted dates into dd-mm-yyyy format |
| Discharge Date | Converted dates into dd-mm-yyyy format |

## ⚙️ Feature Engineering

Two additional analytical fields were created:

1. **Age Group:** Categorized patients into four groups:
   - 18–34
   - 35–49
   - 50–64
   - 65+

2. **Length of Stay:** Calculated the duration between admission and discharge dates to support billing and hospitalization analysis.

## 📊 Key Analytical Areas

### 1. Medical Condition Analysis by Age Group

Analyzed the distribution of six medical conditions across different age groups.

**Key Findings:**
- Asthma is the leading condition among patients aged 18–34.
- Hypertension is the leading condition across the 35–49, 50–64, and 65+ age groups.
- The 65+ age group accounts for the highest number of admissions, with 3,071 patients.
- Hypertension has the highest overall admission count
