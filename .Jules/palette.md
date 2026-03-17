## 2025-03-17 - MQL5 On-Chart Dashboard UX
**Learning:** In MetaTrader 5 Expert Advisors, using `Comment()` within shared libraries for transient logs (e.g., "Order Opened") causes visual flickering and overwrites any main EA dashboard. Moving library logs to `Print()` and reserving `Comment()` for a centralized `UpdateDashboard()` function ensures a stable and professional UI.
**Action:** Always replace `Comment()` with `Print()` in utility/library files and implement a dedicated UI refresh function in the main EA file.
