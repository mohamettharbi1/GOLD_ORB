## 2026-06-11 - On-Chart Transparency in MQL5
**Learning:** In non-web environments like MetaTrader, on-chart dashboards are the equivalent of a primary UI. Providing real-time status (Active/Halted), drawdown, and event logs directly on the chart is critical for transparency and prevents the EA from feeling like a "black box."
**Action:** Always implement a centralized `UpdateDashboard()` function using `Comment()` or `ChartObjects` and ensure library-level feedback is redirected to logs to avoid UI flickering.
