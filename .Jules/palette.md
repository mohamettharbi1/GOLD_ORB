## 2025-05-15 - [Expert Advisor Dashboard Visibility]
**Learning:** In MQL5 Expert Advisors, "silent halts" (e.g., stopping trading due to drawdown) are a major UX failure. Users need immediate, on-chart feedback to know the EA's current state and why it may not be executing trades.
**Action:** Always implement a real-time on-chart dashboard using the 'Comment()' function that clearly displays the EA's operational status, key metrics, and the reason for the last significant event. Ensure 'OnDeinit' cleans up this dashboard.
