# Tableau Calculated Fields & Business Logic

This document describes the semantic layer and calculated fields used in
Finance Copilot. All logic is designed to be explainable, auditable, and
finance-friendly.

---

## Expense Category

Expenses are categorized using keyword-based rules applied to the
transaction description.

### Logic (Simplified)

- **Travel** → keywords like `uber`, `ola`, `flight`
- **Software** → keywords like `aws`, `cloud`, `github`
- **Office Supplies** → keywords like `office`, `stationery`
- **Utilities** → keywords like `internet`, `electricity`
- **Unknown** → no confident keyword match

Unknown categories are intentionally preserved to surface ambiguity
instead of hiding it.

---

## Tax Claimable Flag

Determines whether tax is claimable for a transaction.

$$
\text{Tax Claimable} =
\begin{cases}
\text{Yes}, & \text{Tax Amount} > 0 \\
\text{No}, & \text{Tax Amount} = 0
\end{cases}
$$

---

## Claimable Tax Amount

$$
\text{Claimable Tax Amount} =
\begin{cases}
\text{Tax Amount}, & \text{Tax Amount} > 0 \\
0, & \text{otherwise}
\end{cases}
$$

---

## Non-Claimable Spend

$$
\text{Non-Claimable Spend} =
\begin{cases}
\text{Expense Amount}, & \text{Tax Amount} = 0 \\
0, & \text{otherwise}
\end{cases}
$$

---

## Risk Signals

Each transaction is evaluated using three binary risk signals:

- **High Amount Flag** — expense exceeds a defined threshold
- **Missing Tax Flag** — tax amount equals zero
- **Unknown Category Flag** — category is `Unknown`

---

## Risk Score

$$
\text{Risk Score} =
\mathbb{1}(\text{High Amount}) +
\mathbb{1}(\text{Missing Tax}) +
\mathbb{1}(\text{Unknown Category})
$$

Where $\mathbb{1}(\cdot)$ is an indicator function that evaluates to 1
when the condition is true, and 0 otherwise.

---

## Risk Level Mapping

$$
\text{Risk Level} =
\begin{cases}
\text{High}, & \text{Risk Score} \geq 3 \\
\text{Medium}, & \text{Risk Score} = 2 \\
\text{Low}, & \text{Risk Score} = 1 \\
\text{None}, & \text{Risk Score} = 0
\end{cases}
$$

---

## Design Principles

- Rule-based, not ML-driven
- Transparent and explainable logic
- Optimized for finance trust and auditability
- Designed for fast, actionable decision-making
