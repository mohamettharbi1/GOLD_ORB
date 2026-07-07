## 2025-05-23 - Centralized On-Chart Transparency
**Learning:** In MQL5 Expert Advisors, providing real-time on-chart transparency is critical for user trust. Without it, the EA acts as a "black box," causing user anxiety during periods of inactivity or when safety limits (like drawdown) are hit.
**Action:** Always implement a centralized dashboard using `Comment()` that summarizes the system's state, account health, and the last significant event. Redirect transient library-level feedback to the Expert log to maintain dashboard stability.
