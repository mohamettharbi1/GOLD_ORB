## 2024-05-24 - [Real-time On-chart Dashboard]
**Learning:** In MetaTrader 5 Expert Advisors, operational transparency is a key UX requirement. Adding a real-time on-chart dashboard provides immediate feedback on the bot's state, preventing user anxiety during "silent" periods of inactivity or risk-induced halts.
**Action:** Centralize chart feedback in a single `UpdateDashboard()` function and ensure that included libraries do not use `Comment()`, as it overwrites the main dashboard. Always include an `OnDeinit()` handler to clear the chart when the EA is removed.
