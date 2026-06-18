# Palette UX Journal - GOLD_ORB

## 2024-05-23 - [Improved Transparency through Centralized Dashboard]
**Learning:** In MQL5 Expert Advisors, providing real-time on-chart transparency is essential for a good user experience. Relying on the 'Experts' log for critical status updates (like drawdown halts) is insufficient as it requires the user to switch tabs. Centralizing feedback into a clean, emoji-supported dashboard makes the EA's state immediately accessible.
**Action:** Implement a centralized `UpdateDashboard()` function and ensure library-level `Comment()` calls are replaced with `Print()` to avoid UI clobbering.
