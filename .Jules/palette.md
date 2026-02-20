## 2025-05-14 - [MQL5 Dashboard Pattern]
**Learning:** For trading bots (Expert Advisors), "silent halts" due to risk management are a major UX failure. Providing a real-time on-chart dashboard using `Comment()` significantly improves user trust and visibility.
**Action:** Always implement a centralized `UpdateDashboard()` function that is called after any state change and during the main tick loop, displaying status, account metrics, and recent events.
