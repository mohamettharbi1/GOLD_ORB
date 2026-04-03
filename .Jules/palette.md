## 2024-04-03 - [Micro-UX Dashboard for MQL5 Expert Advisor]
**Learning:** In MQL5 Expert Advisors, visual feedback via `Comment()` can be easily overwritten by transient library-level messages. Centralizing UI control in the main EA by replacing library-level `Comment()` calls with `Print()` is essential for a stable on-chart dashboard.
**Action:** Always replace library-level `Comment()` with `Print()` and use a centralized `UpdateDashboard()` function in the main EA to maintain a persistent user interface on the chart.
