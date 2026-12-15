# Project Report Template

## Title
Customer Engagement & Product Utilization Analytics for Retention Strategy

## 1. Abstract
This project examines historical bank-customer churn through customer engagement and product-depth indicators. A Python-based analysis and Streamlit dashboard compare retention across activity status, product count, credit-card ownership, and customer segments. The dashboard also provides configurable rules to identify potentially high-value customers who may be disengaged. The analysis is descriptive and intended to support retention strategy exploration rather than make validated individual-level churn predictions.

## 2. Introduction
Customer retention is important to banking relationships. A customer may have a high account balance or estimated salary but still show low engagement. This project explores whether activity status and product depth are associated with historical churn and how analytics can help prioritize further investigation.

## 3. Problem statement
[Describe the retention problem in your own words and connect it to the project dataset.]

## 4. Objectives
- Analyze engagement and historical churn.
- Compare retention by number of products.
- Examine balance and engagement together.
- Identify potentially high-value disengaged customer records using transparent thresholds.
- Communicate insights through an interactive dashboard.

## 5. Dataset description
- Dataset name/source: [Enter actual source and citation/license.]
- Number of rows before cleaning: [Enter actual count.]
- Number of rows analyzed: [Enter actual count.]
- Target: `Exited` (1 = churned, 0 = retained).
- Engagement indicator: `IsActiveMember` (1 = active, 0 = inactive).
- Product count: `NumOfProducts`.
- Other fields: [List the fields actually used.]

Do not include personally identifiable customer information in the report or screenshots.

## 6. Tools and technologies
Python, Pandas, NumPy, Streamlit, Plotly, and GitHub.

## 7. Data preparation
[Document missing-value handling, duplicate checks, invalid values, excluded records, and any transformations actually performed. Include counts from your run.]

## 8. Exploratory data analysis and results
Insert charts and describe only the results produced by your dataset.

### 8.1 Overall churn and retention
- Customers analyzed: [ ]
- Churned customers: [ ]
- Retained customers: [ ]
- Overall churn rate: [ ]%

### 8.2 Engagement and churn
- Active-member retention rate: [ ]%
- Inactive-member retention rate: [ ]%
- Engagement Retention Ratio: [ ]
- Interpretation: [ ]

### 8.3 Product count and retention
[Insert a chart/table for each product count with customer count and retention rate. Mention small group sizes where relevant.]

### 8.4 Balance and engagement
[Compare inactive and active customers across balance groups. Do not treat estimated salary as bank-deposit evidence.]

### 8.5 Credit-card ownership
[Report card-holder and non-holder retention and the Credit Card Stickiness Score.]

### 8.6 High-value disengagement
- Balance threshold selected: [ ]
- Estimated-salary threshold selected: [ ]
- Number of records flagged: [ ]
- Interpretation and caveats: [ ]

## 9. Dashboard implementation
Describe the seven dashboard pages and include clear screenshots:
1. Executive Overview
2. Engagement Intelligence
3. Product Utilization
4. High-Value Customer Detector
5. Retention Strength Assessment
6. Segmentation Studio
7. Data Explorer & Methodology

## 10. Key findings
[Write 3–5 evidence-based findings with exact values and chart references. Avoid causal wording.]

## 11. Recommendations
[Make cautious, testable recommendations based on observed segments. Include how the bank could evaluate an intervention.]

## 12. Limitations
- Historical churn labels do not establish future churn.
- Associations do not prove causation.
- The risk flag and Relationship Strength Index are exploratory rules, not validated predictive models.
- Product count does not show product mix or usage frequency.
- Estimated salary is not necessarily salary deposited into the bank.
- Dataset coverage and quality constrain the findings.

## 13. Conclusion
[Summarize what the analysis showed, what the dashboard enables, and what further data or validation would be needed.]

## 14. References
[List the dataset source, documentation, and any other sources used. Follow the citation style requested by your institution.]

## 15. Appendix
[Add KPI formulas, additional charts, data dictionary, and dashboard link.]
