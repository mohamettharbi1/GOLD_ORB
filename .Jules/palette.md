## 2025-03-20 - MQL5 On-Chart Dashboards
**Learning:** In MetaTrader 5, the 'Comment()' function is the primary way to provide real-time UI feedback on the chart. To prevent flickering, it's crucial to centralize 'Comment()' calls and replace any 'Comment()' calls in included libraries with 'Print()'.
**Action:** Always use a centralized 'UpdateDashboard()' function in the main Expert Advisor and ensure libraries use 'Print()' for logging instead of 'Comment()'.

## 2025-03-20 - MQL5 Emojis and UX
**Learning:** Emojis are supported in MQL5 'Comment()' strings and significantly improve the 'glanceability' of Expert Advisor status (e.g., ✅ for active, ❌ for halted).
**Action:** Use standard emojis in on-chart dashboards to provide immediate visual status cues.
