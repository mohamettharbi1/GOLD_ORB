## 2026-03-16 - [On-Chart Dashboard Pattern]
**Learning:** In MQL5 Expert Advisors, providing real-time visual feedback on the chart using the 'Comment()' function is a critical UX pattern. It prevents the 'silent halt' problem where an EA stops trading due to risk management but the user is unaware.
**Action:** Always implement a centralized 'UpdateDashboard' function and a 'last_event' variable to communicate EA status and recent actions directly on the chart.
