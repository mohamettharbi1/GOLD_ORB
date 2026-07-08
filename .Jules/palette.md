## 2025-05-23 - Avoiding UI Conflicts in MQL5
**Learning:** In MQL5, the `Comment()` function is global to the chart. If multiple components (e.g., Expert Advisor and Library) use `Comment()`, they will overwrite each other, causing a flickery or "black box" user experience.
**Action:** Centralize UI feedback in the main Expert Advisor's dashboard and redirect library-level feedback to the Expert Log using `Print()`.

## 2025-05-23 - On-Chart Transparency for Expert Advisors
**Learning:** Users of automated trading systems often feel anxious if they don't know the current state of the bot (Active vs. Stopped) or the distance to a hard stop (Drawdown).
**Action:** Always provide a real-time on-chart dashboard showing critical system status, balance, and the last event processed to ensure transparency and build trust.
