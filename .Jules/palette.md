## 2024-05-23 - [Informative Chart Dashboard for EAs]
**Learning:** In MetaTrader 5 Expert Advisors, "silent halts" (state changes like drawdown hits that stop trading without visual feedback) are a major UX pain point. Centralizing feedback into a single `UpdateDashboard()` function that uses the `Comment()` function provides a persistent, real-time status window that makes the EA's behavior transparent.
**Action:** Always implement a chart comment dashboard in MQL5 projects to display operational status, risk metrics, and the 'last event' log.
