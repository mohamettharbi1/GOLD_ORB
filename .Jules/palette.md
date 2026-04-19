## 2024-05-23 - [Consolidated Dashboard UX]
**Learning:** In MQL5 environments, library-level `Comment()` calls can cause visual flickering or complete overwrites of custom Expert Advisor dashboards, leading to a poor user experience where critical risk status is hidden.
**Action:** Always redirect library-level feedback to `Print()` and maintain a single, centralized `UpdateDashboard()` function in the main EA file that manages all on-chart visual communication.

## 2024-05-23 - [Emoji Status Cues]
**Learning:** Traders respond well to immediate visual cues. Using emojis (✅, ❌, 🚀, 📉) in on-chart dashboards provides instant operational context without requiring the user to read fine print or logs.
**Action:** Use a consistent emoji palette for operational states (Active, Halted, Placed, Error) in all MQL5 dashboard implementations.
