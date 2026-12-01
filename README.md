# 📊 Telecom Customer Churn Analysis
### Excel-Based Business Analytics Project

An end-to-end telecom customer churn analysis exploring customer behaviour, service usage, customer segmentation, predictive modelling and revenue impact using Microsoft Excel and statistical techniques.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Dataset Overview](#-dataset-overview)
5. [Tools and Technologies](#-tools-and-technologies)
6. [Analysis Framework](#-analysis-framework)
7. [Key Findings](#-key-findings)
8. [Model Performance](#-model-performance)
9. [Business Insights](#-business-insights)
10. [Repository Structure](#-repository-structure)
11. [Project Limitations](#-project-limitations)
12. [Skills Demonstrated](#-skills-demonstrated)
13. [Future Enhancements](#-future-enhancements)
14. [Project Status](#-project-status)

---

## 📖 Project Overview

Customer churn is a significant business challenge in the telecommunications industry. Understanding why customers discontinue services can help businesses identify at-risk customer segments and develop better retention strategies.

This project analyses a telecom customer dataset containing 4,250 records to investigate customer churn patterns, service usage behaviour, customer segmentation and potential revenue impact.

The project uses Microsoft Excel for data preparation, calculations, exploratory analysis, statistical analysis and customer segmentation, supported by Python-based statistical modelling.

The analysis is structured around 25 business questions, progressing from descriptive analysis to predictive modelling and financial impact assessment.

---

## 🎯 Business Problem

Telecommunication businesses need to understand:

- Which customer segments demonstrate higher churn rates?
- Are particular service plans associated with higher churn?
- How are customer service interactions related to churn?
- Do customer usage patterns differ across churn segments?
- Can customer segmentation reveal high-risk groups?
- What is the potential financial impact of customer attrition?

This project investigates these questions through structured data analysis.

---

## 🎯 Project Objectives

- Calculate and understand the overall customer churn rate.
- Identify customer segments with higher observed churn.
- Examine relationships between service usage and customer attrition.
- Analyse international and voicemail service plans.
- Perform customer segmentation using rule-based and K-Means approaches.
- Apply logistic regression for churn classification.
- Examine interaction effects between customer attributes.
- Estimate revenue impact and illustrative Customer Lifetime Value (CLV).
- Translate analytical results into business insights.

---

## 📂 Dataset Overview

| Attribute | Details |
|---|---:|
| Industry | Telecommunications |
| Total Customer Records | 4,250 |
| Original Attributes | 20 |
| Churned Customers | 598 |
| Non-Churned Customers | 3,652 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Overall Churn Rate | 14.07% |
| Customer Retention Rate | 85.93% |

The dataset contains customer information, service plan details, usage metrics, customer service interactions and churn status.

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data preparation, formulas, exploratory analysis, segmentation and financial calculations |
| Python | Supporting statistical modelling and analysis |
| Logistic Regression | Customer churn classification |
| K-Means Clustering | Customer usage segmentation |
| GitHub | Project documentation and version control |

---

## 🔍 Analysis Framework

The project is organised into 25 business questions across three analytical levels.

### 1. Basic Analysis (Q1–Q10)

Focus: Understanding overall churn patterns and customer behaviour.

Areas explored:

- Overall customer churn rate.
- Account length and customer retention.
- International Plan and customer churn.
- Customer service calls and churn.
- Day, evening and night service charges.
- Daytime usage patterns.
- Voice Mail Plan and churn.
- International usage and charges.
- Correlation analysis.
- Evening charges and customer churn.

### 2. Intermediate Analysis (Q11–Q20)

Focus: Identifying patterns across customer segments.

Areas explored:

- Area-code-based churn segmentation.
- Customer service call frequency.
- Account length quartile analysis.
- International charges and churn segmentation.
- Evening usage segmentation.
- Rule-based customer usage segmentation.
- Voice Mail Plan and voicemail message analysis.
- Daytime usage and charge segmentation.
- International Plan and international call volume.
- Customer service call frequency patterns.

### 3. Advanced Analysis (Q21–Q25)

Focus: Applying statistical and analytical techniques to explore complex churn relationships.

Areas explored:

- Logistic regression for churn classification.
- Time-series analysis feasibility assessment.
- K-Means customer segmentation.
- Interaction effects between International Plan and international usage.
- Revenue impact and estimated Customer Lifetime Value.

---

## 📈 Key Findings

The completed analysis revealed several notable patterns.

| Analysis | Key Finding |
|---|---|
| Overall Churn | 14.07% |
| International Plan | 42.17% churn rate among subscribers |
| Customer Service Calls | 50.75% churn rate for customers making 4+ calls |
| Voice Mail Plan | 16.44% churn without the plan vs. 7.37% with the plan |
| High-Usage Segment | 34.01% churn rate |
| K-Means Cluster 1 | 22.34% churn rate |
| Total Revenue | 252,676.27 |
| Revenue Associated with Churned Customers | 39,188.24 |

These results represent observed associations in the dataset and should not be interpreted as proof of causation.

---

## 🤖 Model Performance

### Logistic Regression

A logistic regression model was developed using:

- International Plan
- Customer Service Calls
- Daytime Minutes
- Voice Mail Plan
- Account Length

**Confusion Matrix**

| Metric | Value |
|---|---:|
| True Negatives | 3,560 |
| False Positives | 92 |
| False Negatives | 493 |
| True Positives | 105 |

**Performance Metrics**

| Metric | Result |
|---|---:|
| Accuracy | 86.24% |
| Precision | 53.30% |
| Recall | 17.56% |
| F1-Score | 26.42% |

The model demonstrates relatively high accuracy but low recall, indicating that many actual churn cases were not identified by the classifier.

**Evaluation Note:** These are in-sample results because the model was evaluated on the same dataset used for fitting. Independent test-set validation is a planned improvement.

### K-Means Customer Segmentation

K-Means clustering was performed using five standardised customer usage variables.

The analysis used three clusters.

| Cluster | Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Cluster 1 | 1,477 | 330 | 22.34% |
| Cluster 2 | 1,380 | 138 | 10.00% |
| Cluster 3 | 1,393 | 130 | 9.33% |

Cluster 1 demonstrated the highest observed churn rate among the three clusters.

### Interaction Analysis

An interaction analysis examined the relationship between International Plan and international call usage.

The estimated interaction coefficient was 0.239497, with a p-value of approximately 0.000001027.

The interaction term was statistically significant in the fitted model, while the individual International Plan and international-minute terms were not statistically significant at conventional levels.

---

## 💡 Business Insights

Based on the observed patterns:

1. **Customer Service Interactions:** Customers making four or more service calls demonstrate substantially higher churn rates. This segment may warrant further investigation.

2. **International Plan:** International Plan subscribers show a considerably higher observed churn rate than non-subscribers.

3. **Usage Segmentation:** The high-usage segment demonstrates higher churn than the low- and medium-usage segments.

4. **Customer Segmentation:** K-Means identified a cluster with a noticeably higher churn rate, demonstrating the potential usefulness of usage-based segmentation.

5. **Revenue Impact:** Churned customers account for approximately 15.51% of the calculated total revenue.

6. **Model Improvement:** The logistic regression model's low recall highlights the need for improved churn identification and further validation.

These insights can help guide additional customer research and retention analysis.

---

## 📁 Repository Structure

```text
telecom-customer-churn-analysis/
│
├── README.md
│
├── documentation/
│   ├── Telecom_Customer_Churn_Case_Study_FINAL.docx
│   └── Telecom_Customer_Churn_Solution_Guide_FINAL.docx
│
├── excel-analysis/
│   └── Telecom_Customer_Churn_Analysis_Final.xlsx
│
├── screenshots/
│
└── additional-resources/
```

**Explore the project:**

- [Excel Analysis](./excel-analysis/)
- [Project Documentation](./documentation/)
- [Analysis Screenshots](./screenshots/)
- [Additional Resources](./additional-resources/)

---

## ⚠️ Project Limitations

- The dataset does not contain date or time information, so a meaningful time-series churn analysis could not be performed.
- Logistic regression results are in-sample and have not yet been independently validated using a separate test dataset.
- The model demonstrates low recall, which limits its ability to identify actual churn cases.
- The dataset supports descriptive associations but does not establish causal relationships.
- Revenue and CLV calculations are based on project assumptions and should be treated as illustrative estimates rather than actual future revenue.
- The original dataset provenance and redistribution permissions should be confirmed before publicly sharing the raw data.

---

## 🧠 Skills Demonstrated

- Microsoft Excel
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Excel Formulas and Functions
- Statistical Analysis
- Logistic Regression
- K-Means Clustering
- Customer Segmentation
- Revenue Analysis
- Customer Lifetime Value Estimation
- Business Insight Generation
- Data Interpretation
- Analytical Documentation

---

## 🚀 Future Enhancements

The next phase will expand the project using additional analytical tools.

### Power BI Dashboard

- Develop an interactive customer churn dashboard.
- Visualise customer segments and churn patterns.
- Present revenue and retention insights.
- Enable interactive filtering and exploration.

### SQL Integration

- Store and manage customer data in a relational database.
- Perform customer segmentation using SQL queries.
- Recreate important churn and revenue analyses.
- Explore customer behaviour through structured queries.

### Model Improvements

- Introduce independent training and testing datasets.
- Evaluate additional classification models.
- Improve churn recall.
- Explore model evaluation techniques suitable for imbalanced classification.

---

## 📌 Project Status

| Component | Status |
|---|---|
| Dataset Assessment | Completed |
| Basic Analysis (Q1–Q10) | Completed |
| Intermediate Analysis (Q11–Q20) | Completed |
| Advanced Analysis (Q21–Q25) | Completed |
| Excel Workbook Formatting | Completed |
| K-Means Analysis | Completed |
| Interaction Analysis | Completed |
| Case Study Documentation | Completed |
| Solution Guide | Completed |
| GitHub Repository Setup | Completed |
| README Documentation | Final Update |
| Power BI Dashboard | Planned |
| SQL Analysis | Planned |
| Independent Model Validation | Planned |

---

## 🎯 Project Goal

The goal of this project is to demonstrate how structured data analysis, statistical techniques and business-oriented interpretation can transform customer information into meaningful insights that support better customer retention decisions.

---

