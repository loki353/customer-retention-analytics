# Executive Summary

## Customer Engagement & Product Utilization Analytics for Retention Strategy

**Project platform:** RetainIQ  
**Prepared by:** [Your name]  
**Internship / organization:** [Organization name]  
**Date:** [Submission date]

## Purpose
This project explores how customer engagement and product depth are associated with historical bank-customer churn. It uses customer-level banking attributes and an interactive Streamlit dashboard to summarize retention patterns and highlight customer groups that may warrant further review.

## Business problem
Customer churn may not be explained by demographic attributes or account balance alone. Customers with substantial balances or estimated salaries may still be inactive or have limited product relationships. The project therefore examines engagement status, product count, balance, and credit-card ownership alongside the historical churn outcome.

## Approach
The analysis uses Python, Pandas, NumPy, and Plotly, with Streamlit providing the interactive interface. The workflow includes data loading and validation, data preparation, exploratory comparisons, KPI calculation, customer segmentation, and configurable rule-based identification of potentially high-value disengaged records.

## Dashboard capabilities
- Executive overview of churn and retention.
- Active versus inactive engagement comparisons.
- Retention analysis by number of products.
- High-value disengagement detector with adjustable thresholds.
- Exploratory Relationship Strength Index and credit-card stickiness comparison.
- Customer segmentation, data preview, and CSV exports.

## Key results
**Complete this section after running the dashboard with the actual dataset.**
- Number of customers analyzed: [ ]
- Overall churn rate: [ ]%
- Active-member retention rate: [ ]%
- Inactive-member retention rate: [ ]%
- Engagement Retention Ratio: [ ]
- Retention rates by product count: [Insert table or concise comparison.]
- High-value disengaged records under selected thresholds: [ ]

Do not submit this section with blank values or invented numbers. Use exact results from your analysis.

## Recommendations
1. Review inactive customer segments to understand barriers to engagement.
2. Examine customers with low product depth for relevant, needs-based product education or offers.
3. Prioritize high-balance disengaged records for further review, subject to appropriate privacy, consent, and business rules.
4. Test retention interventions and measure outcomes before scaling them.
5. Improve future analysis by incorporating product categories, transaction/activity history, campaign exposure, and time-based churn information where permitted.

## Limitations
This is a descriptive analysis of historical churn. Relationships observed in the dataset do not establish causation. The high-value risk flag and Relationship Strength Index are exploratory rules and are not validated machine-learning predictions. Product count does not describe detailed product mix or actual usage frequency, and estimated salary is not necessarily salary deposited into the bank.

## Deliverables
- GitHub source repository: https://github.com/loki353/customer-retention-analytics
- Live dashboard: [Insert deployed URL after testing.]
- Project report: [Attach completed report.]
- Dashboard screenshots: [Attach requested screenshots.]

## Conclusion
RetainIQ provides an interactive way to explore the relationship between customer engagement, product depth, and historical churn. It can help analysts identify segments for further investigation and design measurable retention experiments. Its outputs should be treated as decision-support insights, not definitive predictions about individual customers.
