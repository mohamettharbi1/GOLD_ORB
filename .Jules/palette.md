## 2026-02-23 - [MQL5 Dashboard Feedback]
**Learning:** In MQL5 Expert Advisors, providing an on-chart dashboard via `Comment()` is the most effective way to prevent "silent halts" and give users immediate feedback on risk management states. Without it, users are left wondering why a bot isn't trading when limits are hit.
**Action:** Always implement a centralized `UpdateDashboard()` function and a `last_event` string variable to track state changes and trade executions for on-chart feedback.
