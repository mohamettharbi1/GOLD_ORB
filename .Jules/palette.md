## 2025-03-24 - Initial UX Audit for GOLD_ORB
**Learning:** The Expert Advisor currently operates with minimal on-chart feedback. High-risk events like drawdown hits or loss streaks halt trading silently (or via `printf` to the log), which can lead to user confusion. A real-time on-chart dashboard is essential for transparency in automated trading.
**Action:** Implement a persistent on-chart dashboard using `Comment()` and `StringFormat()` to provide immediate visibility into EA status, account metrics, and recent events.
