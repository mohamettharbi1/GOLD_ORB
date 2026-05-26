## 2025-05-07 - MQL5 On-Chart Transparency
**Learning:** In MetaTrader Expert Advisors, users often feel blind if they don't see real-time state (balance vs peak capital, drawdown, halt reasons). A "black box" EA is stressful for traders.
**Action:** Always implement a centralized `UpdateDashboard` using `Comment()` and redirect library-level `Comment()` calls to `Print()` (Expert log) to avoid UI flickering and ensure the dashboard remains the source of truth on-chart.
