# Palette UX Journal - GOLD_ORB

## 2025-05-23 - Real-time On-Chart Transparency
**Learning:** In MQL5 Expert Advisors, the UI is the trading chart. A "black box" EA that doesn't report its state on-chart leads to user anxiety and lack of trust. Using `Comment()` to provide a persistent dashboard of balance, drawdown, and the last significant event provides immediate reassurance that the system is operating as expected.
**Action:** Always implement a centralized `UpdateDashboard()` function that aggregates system state and uses `Comment()` to display it, while ensuring other library components don't overwrite it.
