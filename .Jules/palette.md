## 2026-02-08 - [Real-time EA Dashboard]
**Learning:** In headless or chart-attached trading environments like MetaTrader 5, users often feel disconnected from the bot's internal state (e.g., why did it stop trading?). Centralizing state feedback into an on-chart dashboard using `Comment()` significantly improves user trust and visibility.
**Action:** Always implement a `UpdateDashboard()` pattern in MQL5 projects to expose critical status flags like `execute_trade` and risk metrics.
