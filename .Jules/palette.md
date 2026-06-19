## 2024-05-23 - On-Chart Transparency in MQL5
**Learning:** In non-web environments like MetaTrader 5, real-time on-chart transparency via dashboards is critical to avoid a 'black box' user experience. Users need to see current status, risk metrics, and event logs directly on the chart to feel in control and trust the automation.
**Action:** Always implement a centralized on-chart dashboard (using `Comment()` or graphical objects) that summarizes the system state and recent activities. Ensure library-level feedback is redirected to the experts log to avoid interfering with this dashboard.
