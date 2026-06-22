## 2025-05-23 - Centralized Transparency in MQL5

**Learning:** Real-time on-chart transparency is essential in MQL5 expert advisors to avoid a "black box" user experience. Using a centralized dashboard via `Comment()` provides immediate feedback on system status, risk levels, and recent events.

**Action:** Consolidate all on-chart feedback into a single `UpdateDashboard()` function and redirect secondary library-level feedback (like order execution logs) to the Expert log using `Print()` to prevent UI flickering or overwriting.
