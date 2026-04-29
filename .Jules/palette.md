## 2025-05-14 - Centralized Dashboard for MQL5 EAs
**Learning:** In MQL5, multiple calls to `Comment()` overwrite each other. Using a centralized `UpdateDashboard()` function called at the end of `OnTick` ensures a stable UI.
**Action:** Redirect library-level `Comment()` calls to `Print()` and use a single `Comment()` in the main EA for the dashboard.
