## 2026-02-26 - [Expert Advisor On-Chart Dashboard]
**Learning:** Expert Advisors often run "silently," making it difficult for users to understand why trading has halted (e.g., drawdown limits or loss streaks). Providing a real-time on-chart dashboard using `Comment()` significantly improves the user experience by making the EA's internal state visible.
**Action:** Always implement a centralized `UpdateDashboard()` function and a `last_event` tracker in MQL5 projects to provide immediate feedback on risk management actions and trade executions.
