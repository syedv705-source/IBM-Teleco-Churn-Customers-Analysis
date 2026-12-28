# Telco Customer Churn Analysis — Power BI Dashboard

An end-to-end 4-page Power BI report analyzing customer retention, churn drivers, and monthly revenue exposure across **7,043 telecom customers** using the `Telco-Customer-Churn.csv` dataset (21 columns).

## Executive Snapshot
- **Total Customers:** 7,043
- **Churned Customers:** 1,869 (**26.54%** churn rate | **73.46%** retention rate)
- **Total Monthly Billing:** $456,116.60 (average monthly charge: $64.76)
- **Churned Monthly Billing Exposure:** $139,130.85

## Report Architecture
1. **Executive Overview:** Top-line KPI strip, churn donut breakdown, tenure trend, contract-level churn comparison, and interactive slicers.
2. **Customer & Contract Analysis:** Demographic churn views (senior status, dependents, gender, partner) paired with a chronologically sorted **Tenure Group × Contract** risk heatmap matrix.
3. **Services & Payment Deep-Dive:** Churn analysis across `InternetService`, `OnlineSecurity`, `TechSupport`, and `PaymentMethod`, plus a **Decomposition Tree** and executive insights callout.
4. **Financial Exposure & Recommendations:** Revenue and tenure KPIs, charge-bucket churn distribution, and actionable retention recommendations.

## Technical Implementation
- **Data Prep & Modeling:** Cleaned source attributes, engineered `Tenure Group` and `Charge Bucket` segments, and configured custom sort columns (`Tenure Sort`, `Charge Sort`) for chronological visuals.
- **DAX Measures:** `Total Customers`, `Churned Customers`, `Churn Rate`, `Retention Rate`, `Retained Customers`, `Total Monthly Billing`, `Churned Monthly Billing`, `Avg Monthly Charge`, and `Avg Tenure (Months)`.
- **Visual Design:** Custom 16:9 telecom-themed canvas backgrounds, frosted-glass transparency (`#FFFFFF` at ~35–45% transparency, `#CBD5E1` borders), and consistent percentage/currency formatting.

## Key Findings & Recommendations
- **Contract & Fiber Risk:** Month-to-month fiber-optic accounts experience elevated churn; incentivize migration to 1-year or 2-year contracts with targeted value perks.
- **Support & Security Gaps:** Customers without `TechSupport` or `OnlineSecurity` churn at much higher rates than protected cohorts; trial bundles in early tenure can reduce drop-off.
- **Payment Friction:** `Electronic check` shows higher churn than automated payment options; encourage auto-pay enrollment via bank transfer or credit card.

## Repository Contents
- `Telco-Customer-Churn-Dashboard.pbix` — Power BI report file
- `assets/` — Exported 16:9 page screenshots and custom canvas backgrounds

## Dashboard Previews

### 1. Executive Overview
![Executive Overview](<img width="1167" height="745" alt="Executive Overview-1" src="https://github.com/user-attachments/assets/72bfa51c-4c79-4f96-ad56-5fc26d734f8f" />)

### 2. Customer & Contract Analysis
![Customer & Contract Analysis](<img width="1163" height="747" alt="Customer   Contract Analysis-2" src="https://github.com/user-attachments/assets/b4e3a4fd-1796-4c46-9a25-3338c50c0573" />)

### 3. Services & Payment Deep-Dive
![Services & Payment Deep-Dive](<img width="1162" height="742" alt="Services   Payment Deep-Dive-3" src="https://github.com/user-attachments/assets/742ebaad-16ef-42c9-b8ba-13bd64229689" />)

### 4. Financial Exposure & Recommendations
![Financial Exposure & Recommendations](<img width="1167" height="742" alt="Financial Exposure   Recommendations-4" src="https://github.com/user-attachments/assets/755129e4-44ad-45a6-86cb-c50f7a03222f" />)

