## 2025-05-07 - Necessity of on-chart transparency
**Learning:** In MQL5 EAs, users often feel like they are looking at a 'black box'. Providing real-time state information on the chart (active/halted, drawdown, last event) significantly improves trust and usability.
**Action:** Always implement a centralized on-chart dashboard using Comment() or ChartObjects to surface internal state.
