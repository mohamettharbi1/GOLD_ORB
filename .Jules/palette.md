## 2026-06-11 - Shared UI Resource Management in MQL5
**Learning:** The MQL5 `Comment()` function is a global shared resource. If included libraries (like `Trade.mqh`) call `Comment()`, they will overwrite the Expert Advisor's main dashboard, causing a flickering or "black box" user experience where critical status information is lost.
**Action:** When implementing a centralized on-chart dashboard, audit all included files for `Comment()` calls and redirect transient or library-level messages to `Print()` (the Expert Log) to preserve the dashboard's persistence and readability.
