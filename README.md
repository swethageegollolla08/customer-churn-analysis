# Customer Churn Analysis Dashboard

## 1. Project Overview

This project analyzes 10,000 bank customer records to understand customer churn patterns, identify high-risk customer segments, and generate actionable customer retention insights.

The project uses Excel for data preparation, Google BigQuery for SQL-based analysis, and Power BI for interactive data visualization.

## 2. Business Problem

Customer churn is an important challenge for banks because losing existing customers can affect customer retention and business performance.

The objective is to identify customer segments with higher churn rates and understand the factors associated with customer exits.

## 3. Business Objectives

- Measure the overall customer churn rate.
- Identify geographical regions with higher churn.
- Analyze churn across age groups and product holdings.
- Compare churn among active and inactive customers.
- Examine the relationship between complaints and customer exits.
- Segment customers based on rule-based risk scores.

## 4. Dataset

- Dataset: Bank Customer Churn Records
- Source: Kaggle
- Total records: 10,000
- Target column: `Exited`
- `Exited = 1`: Customer churned
- `Exited = 0`: Customer retained

## 5. Tools & Technologies

- Microsoft Excel – Data cleaning and exploration
- Google BigQuery – Cloud-based SQL analysis and reusable views
- SQL – Data validation, aggregation, segmentation and risk scoring
- Microsoft Power BI – Interactive dashboard and data visualization

## 6. Analysis Approach

### Step 1: Data Preparation – Excel

- Reviewed customer records for missing values and duplicate records.
- Checked data consistency and column formats.
- Prepared the dataset for further analysis.

### Step 2: Data Analysis – Google BigQuery

- Uploaded the 10,000 customer records into BigQuery.
- Performed data quality checks and duplicate customer ID validation.
- Analyzed overall churn, geography, customer activity, age groups, product holdings and complaints using SQL.
- Applied rule-based customer risk scoring using customer attributes.
- Created four reusable analytical views:
  - `vw_churn_overview`
  - `vw_geography_churn`
  - `vw_customer_segments`
  - `vw_customer_risk`

### Step 3: Dashboard – Power BI

- Connected Power BI to Google BigQuery.
- Retained the existing interactive customer churn dashboard.
- Used BigQuery analytical data to extend the project with customer risk segmentation.
- Presented customer churn metrics and business findings through visualizations.

## 7. Key Findings

- Overall Churn: 2,038 customers exited, representing 20.38% of all customers.
- Customer Complaints: 99.5% observed churn among customers who reported complaints.
- Three Products: 82.7% observed churn among customers holding three products.
- Four Products: 100% observed churn among customers holding four products.

### Customer Risk Segmentation

The rule-based risk scoring analysis grouped customers into three categories:

| Risk Category | Customers | Observed Churn Rate |
|---|---:|---:|
| Low Risk | 5,063 | 0% |
| Medium Risk | 3,297 | 13% |
| High Risk | 1,640 | 99% |

High-risk customers showed a substantially higher observed churn rate than the other groups.

Note: Risk categories are based on rule-based scoring, not a machine-learning prediction model. Observed associations do not establish causation.

## 8. Business Recommendations

- Investigate customer complaints and improve complaint-resolution processes.
- Review customer experiences across product holdings.
- Prioritize retention attention for customers in the high-risk segment.
- Monitor inactive customer segments.
- Track churn trends regularly to evaluate retention efforts.

## 9. Skills Demonstrated

- Data Cleaning and Validation
- Microsoft Excel
- SQL Querying and Aggregation
- Google BigQuery
- Cloud-Based Data Analysis
- Customer Churn Analysis
- Rule-Based Risk Segmentation
- Power BI Dashboard Development
- Data Visualization
- Business Insight Generation
