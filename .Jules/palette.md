## 2026-02-16 - [Real-time On-Chart Dashboard for MQL5 EAs]
**Learning:** In headless or automated trading environments (like MetaTrader 5 Expert Advisors), the "UI" is primarily the chart itself. Providing a real-time status dashboard using the `Comment()` function significantly improves the UX by preventing "silent halts" and giving immediate feedback on risk management status and trade executions.
**Action:** Always implement a centralized `UpdateDashboard()` function that aggregates critical operational metrics and call it after state-changing events (ticks, trades, risk triggers).
