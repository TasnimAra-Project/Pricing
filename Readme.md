# Pricing Data Integrity & Workflow Toolkit

This project combines **data quality auditing**, **process tracking**, and **visual dashboards** to improve pricing governance across departments (Sales, Finance, Supply Chain, IT/Data).

## Features

### 1. Data Integrity Audit Tool (`.xlsm`)
- Automated VBA script to detect:
  - Missing SKUs, Regions, or Prices
  - Duplicate/conflicting prices
  - Outlier prices (deviation from SKU median)
- Exports flagged results into audit report sheets.

### 2. Workflow Documentation (`Pricing_Workflow.xlsx`)
- **Stakeholders**: Role matrix for Sales, Finance, Supply Chain, IT/Data.
- **Systems**: Data sources (ERP, CRM, PIM, DW) with flows.
- **Requests_Log**: Inquiry tracker with calculated cycle times:
  - Status = Pending / Resolved
  - Age Days
  - Finance Turnaround
  - Supply Chain Turnaround
- **As-Is Map**: Swimlane diagram showing the current pricing inquiry process.

### 3. Excel Dashboard
- **PivotTables + Charts** for:
  - Price trends over time
  - % Pending vs Resolved inquiries
  - Top categories with frequent updates
- **KPI cards** for total inquiries, average resolution time, and average price.

## Deliverables
- Automated pricing data audit reports
- Inquiry log with built-in formulas
- Visual workflow documentation
- Interactive dashboard for decision makers

## How to Use
1. Clone/download the repo.
2. Open `Data_Integrity_Audit.xlsm` → enable macros → run `RunAudit`.
3. Use `Pricing_Workflow.xlsx`:
   - Fill Stakeholders and Systems tabs
   - Log new inquiries in `Requests_Log`
   - Update swimlane diagrams (`AsIs_Map`, `ToBe_Map`)
4. Refresh the Dashboard sheet to see KPIs and charts.