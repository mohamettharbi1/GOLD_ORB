## 2025-05-23 - On-Chart Transparency for Expert Advisors

**Learning:** In MQL5 trading environments, the chart is the primary user interface. Using a centralized `Comment()` dashboard provides immediate transparency into the EA's internal state (drawdown, risk limits, last actions), which prevents the "black box" feeling that leads to user anxiety and premature removal of the tool.

**Action:** Always implement a persistent on-chart dashboard and redirect transient library-level feedback to the Expert log to avoid UI flicker and ensure the most critical system status remains visible.
