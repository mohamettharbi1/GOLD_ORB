## 2025-05-15 - On-chart transparency in MQL5
**Learning:** In non-web environments like MetaTrader, on-chart visual feedback (dashboards) is crucial to avoid a "black box" user experience. Using emojis and multiline comments provides immediate, high-visibility status cues for traders.
**Action:** Always implement a centralized `UpdateDashboard()` function and ensure library-level `Comment()` calls are redirected to `Print()` to maintain UI stability.
