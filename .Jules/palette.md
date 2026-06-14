## 2026-06-11 - Dashboard Transparency in MQL5
**Learning:** In non-web environments like MetaTrader, the `Comment()` function is the primary way to provide real-time UI feedback. However, only one `Comment` can exist on a chart at a time.
**Action:** Centralize UI feedback into a single `UpdateDashboard()` function and redirect library-level `Comment()` calls (like those in `Trade.mqh`) to `Print()` to avoid overwriting the main dashboard.
>>>>>>> REPLACE