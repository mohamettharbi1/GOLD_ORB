## 2025-05-15 - [On-Chart Dashboard Pattern for MQL5]
**Learning:** In headless or automated trading environments like MetaTrader 5, "silent" state changes (like risk-based halts) lead to user confusion. Providing a persistent on-chart dashboard via the `Comment()` function is a critical UX pattern for real-time feedback.
**Action:** Always implement a centralized `UpdateDashboard()` function and track the most recent action in a `last_event` variable to keep the user informed.
