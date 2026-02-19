## 2025-02-19 - MQL5 On-chart Dashboard Pattern
**Learning:** In MQL5 Expert Advisors, providing real-time feedback via the 'Comment()' function is a critical UX pattern. It prevents "silent halts" (e.g., when drawdown limits are hit) and gives the user immediate visibility into the EA's state without checking logs.
**Action:** Use a global 'last_event' variable and a centralized 'UpdateDashboard()' function called from 'OnInit' and 'OnTick' to maintain a persistent on-chart UI.
