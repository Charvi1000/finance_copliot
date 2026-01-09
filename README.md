# Finance Copilot: From Spend Visibility to Action

Finance Copilot is a Tableau-powered analytics solution that transforms raw
expense data into actionable decisions. Instead of stopping at dashboards,
it helps finance teams identify what needs attention and act immediately
through Slack alerts.

---

## 🚀 Problem Statement

Finance teams are not short on data — they are short on clarity and timely action.

While expense data is widely available, identifying high-risk transactions,
tax-impacting expenses, or compliance issues often remains manual, reactive,
and time-consuming.

Finance Copilot bridges this gap by converting expense visibility into
actionable insights.

---

## 🧠 How It Works

1. Raw expense data is ingested as CSV
2. Tableau Cloud applies a semantic and logic layer
3. Expenses are categorized using explainable rules
4. Tax impact and risk scores are calculated
5. Insights are visualized through executive dashboards
6. High-risk conditions trigger Slack notifications with Tableau links

---

## 🏗️ Architecture

![Architecture Diagram](docs/architecture.png)

---

## 📊 Dashboards

### Finance Overview
High-level view of total spend, tax impact, category distribution,
and monthly trends.

![Finance Overview](docs/dashboards/finance_overview.png)

### Risk & Compliance
Automatically flagged high-risk transactions with risk levels
and compliance indicators.

![Risk & Compliance](docs/dashboards/risk_compliance.png)

### Expense Drill-Down
Interactive vendor-level and category-level analysis with filters
for investigation.

![Expense Drill-Down](docs/dashboards/drill_down.png)

---

## 🔔 Actionable Alerts

Finance Copilot demonstrates actionable analytics by notifying finance teams
in Slack when high-risk conditions are detected, with direct links back to
Tableau dashboards for investigation.

![Slack Alert](docs/slack_alert_demo.png)

---

## 🛠️ Built With

- Tableau Cloud — semantic modeling and dashboards
- CSV-based financial data
- Slack Incoming Webhooks
- Quadratic AI — data generation and preprocessing

---

## 📌 Notes

- This is a hackathon prototype focused on clarity and explainability
- Logic is rule-based (no machine learning)
- Designed to demonstrate real-world finance workflows

---

## 🔮 Future Scope

- Fully automated alerting using Tableau APIs or Tableau Next
- Integration with live accounting and ERP systems
- Adaptive risk thresholds and role-based notifications
- Predictive insights layered on top of the semantic model
