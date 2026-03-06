## 2025-05-14 - [MQL5 Dashboard Centralization]
**Learning:** In MetaTrader 5 Expert Advisors, multiple calls to the `Comment()` function from different modules or included libraries cause the on-chart display to flicker or overwrite each other. Centralizing UI updates into a single `UpdateDashboard()` function in the main EA file is essential for a stable user interface.
**Action:** Always replace `Comment()` calls in reusable library components (like `Trade.mqh`) with `Print()` for logging, and reserve `Comment()` exclusively for a dedicated dashboard function in the main EA entry point.
