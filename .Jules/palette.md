## 2025-05-15 - Improving MetaTrader 5 Expert Advisor Transparency
**Learning:** In MQL5 Expert Advisors, "silent" operations (like risk-management halts) lead to poor UX as users don't know why trading stopped. A centralized `UpdateDashboard` using the `Comment()` function with emojis provides immediate, high-contrast feedback on the chart.
**Action:** Always implement an on-chart dashboard in MQL5 projects to communicate EA state, account metrics, and the most recent events, ensuring all status-altering logic updates a global `last_event` variable.
