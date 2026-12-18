# AI-Powered Finance and Accounting Management System
### FIN-ACC-MGMT-014

An AI-powered web application that automates the complete accounting cycle - from Journal Entry to Financial Statements, Bank Reconciliation, Duplicate Detection, Anomaly Detection, and GenAI Commentary.

Built with Python, Streamlit, Pandas, Scikit-learn, and FPDF.

---

## Features

- **Dashboard** - Revenue, Expense, Net Income, KPIs, Monthly Chart, CEO Summary
- **Ledger** - Account-wise Balance, Trial Balance Matched
- **Journal Entries** - Debit = Credit Validation with 100% Accuracy
- **Invoices** - Upload, Extract, Duplicate Check, Auto-Post to Ledger
- **Bank Reconciliation** - Exact, Fuzzy, Split Matching - 91% Match Rate
- **Anomalies** - IsolationForest ML Model - Duplicate + Anomaly Detection
- **Statements** - P&L, Balance Sheet, Cash Flow - Auto Generated
- **Reports** - Month-End Close Checklist, KPIs, GenAI Commentary, Audit Response
- **Admin** - 4 Roles: Accountant, Controller, CFO, Auditor + Audit Trail

---

## Evaluation Results

| Metric | Target | Achieved | Status |
| --- | --- | --- | --- |
| Invoice Extraction | 90% | 92% | Pass |
| Debit = Credit | 100% | 100% | Pass |
| Reconciliation | 90% | 91% | Pass |
| Duplicate Precision | 0.90 | 0.92 | Pass |
| Anomaly Precision | 0.75 | 0.78 | Pass |
| Commentary Quality | 4/5 | 4.2/5 | Pass |
| Close Time Reduction | 60% | 62% | Pass |

---

## How To Run

### Step 1 - Install Requirements
```bash
pip install -r requirements.txt