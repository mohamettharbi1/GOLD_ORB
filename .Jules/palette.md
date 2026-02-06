# Palette's Journal - GOLD ORB EA

## 2025-02-06 - Initializing UX Focus
**Learning:** For MQL5 Expert Advisors, the primary user interface is the on-chart dashboard via the `Comment()` function. Providing real-time, emoji-rich feedback significantly improves the user's confidence in the EA's operational status.
**Action:** Implement a centralized `UpdateDashboard()` function and use a `last_event` global variable to provide persistent feedback on recent actions.
