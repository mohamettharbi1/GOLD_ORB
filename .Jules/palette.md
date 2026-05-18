## 2025-05-07 - [MQL5 Operational Transparency]
**Learning:** In MetaTrader, Expert Advisors often run as "black boxes" where users cannot easily see the current state (drawdown, trading status, or reason for inactivity) without digging into logs. Providing an on-chart dashboard improves user trust and immediate understanding of the system's health.
**Action:** Implement a centralized `UpdateDashboard()` function using the `Comment()` function and ensure library-level feedback is redirected to `Print()` to prevent visual flickering on the chart.
