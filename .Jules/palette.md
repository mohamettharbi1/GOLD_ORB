## 2025-05-23 - Real-time on-chart transparency
**Learning:** In MQL5 Expert Advisors, users need immediate visual feedback to understand the system's current state and avoid the 'black box' experience. Standard `Comment()` calls from multiple libraries can conflict and overwrite each other, leading to a fragmented UI.
**Action:** Centralize UI feedback in a single `UpdateDashboard()` function within the main EA file, and redirect transient library-level messages to the Expert Log using `Print()`.
