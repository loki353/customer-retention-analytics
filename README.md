# RetainIQ — Customer Retention Intelligence Platform

**Project:** Customer Engagement & Product Utilization Analytics for Retention Strategy  
**Application:** Interactive Streamlit dashboard

RetainIQ explores how customer engagement, product depth, account balance, and credit-card ownership are associated with historical bank-customer churn. It helps an analyst identify customer groups that may benefit from retention attention.

## Dashboard modules

1. **Executive Overview** — customer count, churn and retention rates, activity, and product-count comparisons.
2. **Engagement Intelligence** — active/inactive customer retention comparisons and engagement patterns by geography and age group.
3. **Product Utilization** — customer distribution and observed retention by number of products.
4. **High-Value Customer Detector** — adjustable balance/salary thresholds and transparent rules to identify potentially valuable customers who are inactive or have low product depth.
5. **Retention Strength Assessment** — documented exploratory Relationship Strength Index and credit-card stickiness comparison.
6. **Segmentation Studio** — interactive customer filters and CSV export.
7. **Data Explorer & Methodology** — prepared-data preview, data-quality summary, KPI definitions, and limitations.

## Technology

- Python
- Pandas and NumPy
- Streamlit
- Plotly

## Dataset

The application expects a bank-customer churn CSV containing these fields:

`CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary, Exited`

`CustomerId`, `Surname`, and `Year` are optional. Column names are normalized for common case, spacing, and underscore variations.

- `Exited`: 1 = churned; 0 = retained.
- `IsActiveMember`: 1 = active; 0 = inactive.
- `HasCrCard`: 1 = credit-card holder; 0 = not a holder.

Place a permitted-to-share CSV in the repository root using one of these filenames:
- `European_Bank 2.csv`
- `European_Bank 3.csv`
- `European_Bank.csv`

Alternatively, upload a CSV using the dashboard sidebar. **No customer dataset is included by default.** Do not commit private, confidential, or personally identifiable banking data to a public repository. Confirm the dataset's license and sharing permission before uploading it.

## Run locally

Python 3.9+ is recommended.

```bash
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`) and upload your CSV if it is not bundled.

## Deploy on Streamlit Community Cloud

1. Push `app.py`, `requirements.txt`, and `README.md` to GitHub.
2. Sign in to Streamlit Community Cloud and create an app from this repository.
3. Select branch `main` and main file path `app.py`.
4. Deploy, then upload a permitted dataset in the app or add a permitted CSV to the repository root.
5. Test all seven pages, filters, and CSV downloads after deployment.

## KPI definitions

- **Engagement Retention Ratio:** active-member retention rate divided by inactive-member retention rate. A value above 1 indicates higher observed retention among active members.
- **Product Depth Index:** product count scaled to the maximum product count in the analyzed dataset (0–100).
- **High-Balance Disengagement Rate:** inactive customers meeting the selected balance threshold divided by all customers meeting that threshold.
- **Credit Card Stickiness Score:** card-holder retention rate minus non-holder retention rate, in percentage points.
- **Relationship Strength Index (RSI):** exploratory 0–100 heuristic: active membership (30 points), product count (up to 30), credit-card ownership (20), and positive balance (20).

## Data preparation and validation

The app standardizes supported column names, converts numeric fields, excludes rows without a churn outcome, and fills selected missing numeric/categorical values using documented defaults. Binary fields `Exited`, `HasCrCard`, and `IsActiveMember` are checked to contain only 0 or 1; invalid values stop the analysis with a corrective message rather than being silently clipped.

## Important limitations

- The dashboard analyzes historical labels and associations; it does not prove causation.
- The high-value flag and RSI are transparent exploratory rules, **not validated machine-learning predictions**.
- `NumOfProducts` gives product count, not product-category mix or actual usage frequency.
- `EstimatedSalary` should not be interpreted as salary deposited into this bank.
- Results depend on the uploaded dataset and its quality. Review small customer groups carefully.
- Validate business actions with domain experts and measured experiments before operational use.
- Protect customer privacy and comply with the dataset license and applicable data-protection requirements.

## Internship submission checklist

- GitHub repository link
- Streamlit deployment link (after deployment and testing)
- Project report with dataset-specific results and screenshots
- Dashboard screenshots
- Short demo video or presentation, if requested by the portal
- Internship certificate / mentor details only if the portal requests them

See [INTERNSHIP_SUBMISSION.md](INTERNSHIP_SUBMISSION.md) for a copy-ready project summary and [PROJECT_REPORT_TEMPLATE.md](PROJECT_REPORT_TEMPLATE.md) for a report structure. Replace all placeholders with your actual dataset findings before submitting.
