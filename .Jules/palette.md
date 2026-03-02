## 2024-05-24 - On-Chart Dashboards for MQL5 EAs
**Learning:** In MetaTrader 5, algorithmic traders lack immediate visual feedback when an Expert Advisor (EA) halts due to risk management. A "silent halt" is a major UX friction point.
**Action:** Always implement a central `UpdateDashboard()` function that uses `Comment()` to display Status, Drawdown, and a "Last Event" log on the chart. Ensure `OnDeinit` clears this comment to maintain a clean workspace.

## 2024-05-24 - MQL5 Boolean Logic and Braces
**Learning:** Single-statement conditional blocks without braces are prone to logic errors in MQL5 when secondary actions (like updating a UX state) are added later.
**Action:** Always use explicit curly braces `{}` for conditional blocks in MQL5 to ensure both logic and UX updates are correctly scoped.
