# Credit Risk & Loan Default Analytics

An interactive Tableau Public dashboard suite built to analyze borrower default patterns, track portfolio exposure, and test underwriting cutoff rules on a retail loan dataset.

**Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/gonesagar/viz/CreditRiskLoanDefaultAnalytics/CreditRiskExecutiveStory)

---

## Project Overview
In retail lending, high default rates in specific borrower segments can quickly erode portfolio returns. I built this three-part Tableau workbook to answer three practical questions for a credit risk team:
- Which loan purposes, credit grades, and home-ownership categories carry the highest default rates?
- How do debt-to-income (DTI) burden and interest rates relate to expected financial loss?
- How much capital can be saved by tightening maximum income-burden cutoffs during underwriting?

---

## Dashboard Breakdown

### 1. Executive Overview & Portfolio Risk Drivers
- **Summary Metrics:** Tracks 16,446 total loan applications, an overall portfolio default rate of 31.0%, total loan exposure, and average interest rates.
- **Risk Concentration:** Breaks down default rates by **Loan Grade**, **Loan Purpose** (such as Debt Consolidation, Medical, and Venture), and **Home Ownership** status to pinpoint where defaults cluster.

![Executive Overview](1_executive_overview.png)

### 2. Risk & Loss Matrix
- Maps **Expected Loss ($)** across borrower risk tiers to quantify the financial impact of defaults.
- Compares **Interest Rate vs. Credit Grade** and **Income Burden vs. Default Risk** to evaluate whether higher-risk borrowers are priced appropriately.

![Risk & Loss Matrix](2_risk_loss_matrix.png)

### 3. Underwriting & Policy Simulator
- Uses an interactive parameter (`Max Income Burden Cutoff %`) so risk analysts can test stricter debt-to-income thresholds in real time.
- Displays **Capital Saved by Policy ($)** alongside **Age vs. Income Risk Quadrants** and **Credit History Vintage Curves** to show the trade-off between tightening approvals and reducing losses.

![Underwriting & Policy Simulator](3_underwriting_simulator.png)

---

## Tools & Methods
- **Visualization & BI:** Tableau Public (Storyboards, Parameters, Calculated Fields, Risk Tiering)
- **Risk Metrics Analyzed:** Default Rate (%), Debt-to-Income (DTI) Burden, Expected Loss Exposure, Risk-Adjusted Pricing
- **Design Approach:** Structured into an executive sequence moving from high-level portfolio KPIs to granular loss drivers and policy simulation

---

## Contact
**Sagar Kumar Choudhary**  
- Tableau Public: [public.tableau.com/app/profile/gonesagar](https://public.tableau.com/app/profile/gonesagar/vizzes)  
- LinkedIn: [linkedin.com/in/gonesagar](https://www.linkedin.com/in/gonesagar)  
- Credly: [credly.com/users/gonesagar](https://www.credly.com/users/gonesagar)
