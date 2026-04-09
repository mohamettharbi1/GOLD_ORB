## 2024-05-16 - MQL5 On-chart Dashboard UX
**Learning:** In MQL5 trading interfaces, the 'Comment()' function is the primary and most accessible way to provide real-time status updates without complex GUI libraries. To avoid 'silent' operation, critical state changes (like risk halts) must be visually communicated with clear status indicators and event logs.
**Action:** Always implement a dashboard that summarizes account health and execution status, and ensure 'OnDeinit' clears the chart to maintain a professional user experience.
