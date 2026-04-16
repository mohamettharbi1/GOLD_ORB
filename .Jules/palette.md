## 2025-05-14 - Real-time on-chart feedback for MetaTrader 5
**Learning:** In MQL5 Expert Advisors, users often feel disconnected from the bot's internal state. Providing a real-time on-chart dashboard using `Comment()` significantly improves the user experience by making risk management actions (like trading halts) and execution status visible immediately.
**Action:** Use a centralized `UpdateDashboard()` function and a `last_event` global variable to provide consistent, emoji-enhanced feedback on the chart. Always ensure `OnDeinit()` clears these comments to maintain a clean workspace.
