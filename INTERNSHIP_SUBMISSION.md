# Internship Portal — Project Submission Details

Use this as a draft for the internship portal. Edit the fields in square brackets and make sure every statement matches the work you actually completed.

## Project title
**Customer Engagement & Product Utilization Analytics for Retention Strategy (RetainIQ)**

## Project domain
Data Analytics / Banking Analytics / Customer Retention

## Project description
RetainIQ is a Python and Streamlit-based customer retention analytics project. It analyzes historical bank-customer data to understand how customer activity, number of banking products, account balance, and credit-card ownership are associated with customer churn. The dashboard presents interactive visualizations, customer segments, configurable high-value disengagement rules, and exploratory relationship-strength indicators to support data-informed retention planning.

## Problem statement
Banks may lose customers even when those customers have substantial balances or other valuable characteristics. Demographic information alone may not explain this behavior. The project explores engagement and product-depth indicators alongside historical churn outcomes to identify customer groups that may need further retention attention.

## Objectives
- Compare churn and retention among active and inactive customers.
- Examine how the number of products held is associated with churn.
- Identify high-balance or high-estimated-salary customers who are inactive or have low product depth.
- Define transparent engagement and relationship-strength indicators.
- Present findings through an interactive dashboard to support retention strategy discussions.

## Tools and technologies
- Python
- Pandas
- NumPy
- Streamlit
- Plotly
- GitHub

## Methodology
1. Load the customer churn CSV and check required columns.
2. Standardize column names and convert relevant fields to numeric types.
3. Validate binary fields and prepare missing values.
4. Explore churn by engagement, product count, geography, age group, and credit-card ownership.
5. Calculate the project's descriptive KPIs and exploratory Relationship Strength Index.
6. Apply configurable rules to flag potentially high-value disengaged customers.
7. Present the analysis in a multi-page Streamlit dashboard and allow filtered data exports.

## Main deliverable
An interactive Streamlit dashboard with seven sections: Executive Overview, Engagement Intelligence, Product Utilization, High-Value Customer Detector, Retention Strength Assessment, Segmentation Studio, and Data Explorer & Methodology.

## Repository
https://github.com/loki353/customer-retention-analytics

## Live dashboard
[Paste your deployed Streamlit Community Cloud URL here after deployment and testing.]

## Results / key findings
[Replace this section with actual results from your dataset. Include the number of records analyzed, overall churn rate, active vs. inactive retention comparison, product-count comparison, and the number of high-value disengaged records under your selected thresholds. Do not invent or estimate results.]

## Learning outcomes
[Write what you personally learned, for example: data cleaning, exploratory data analysis, KPI calculation, interactive dashboard development, visualization, version control, and communicating analytical limitations. Keep only skills you actually practiced.]

## Limitations
The project uses historical churn labels and descriptive relationships. The rule-based risk flag and Relationship Strength Index are exploratory and are not validated predictive models. Product count does not reveal detailed product categories or actual usage frequency. Findings should not be interpreted as causal conclusions.

## Declaration / originality
[Use the wording required by your internship organization. Do not claim that all code or analysis is entirely your original work unless that is accurate. Disclose any public datasets, tutorials, libraries, templates, or AI assistance if the organization requires it.]

## Before clicking Submit
- [ ] Replace the live-dashboard placeholder with a working URL, or state that deployment is not required.
- [ ] Add dataset-specific findings from a successful dashboard run.
- [ ] Attach the final report and screenshots if requested.
- [ ] Confirm that the dataset can legally be shared and contains no confidential personal data.
- [ ] Check the portal's file type, size, and naming requirements.
- [ ] Make sure the GitHub repository and dashboard are accessible to the evaluator.
