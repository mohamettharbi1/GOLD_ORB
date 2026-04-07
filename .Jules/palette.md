## 2026-04-07 - [On-Chart Dashboard for MQL5 EAs]
**Learning:** Real-time feedback is critical for Expert Advisors to prevent "silent halts" when risk limits are hit. The 'Comment()' function is the primary UX mechanism for on-chart dashboards in MetaTrader 5, but it must be cleaned up in 'OnDeinit' to maintain chart professionalism.
**Action:** Always implement 'OnDeinit' with 'Comment("")' when adding on-chart visual elements. Centralize dashboard updates in a dedicated 'UpdateDashboard' function called during initialization and on every tick.
