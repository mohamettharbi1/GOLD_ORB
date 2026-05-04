## 2025-05-15 - On-Chart Transparency in MQL5

**Learning:** In MQL5 Expert Advisors, the absence of a visual dashboard makes the bot feel like a "black box," leading to user anxiety. Centralizing feedback using the `Comment()` function provides immediate operational transparency. However, library-level `Comment()` calls (e.g., in `Trade.mqh`) can overwrite the main dashboard, causing flickering or loss of state.

**Action:** Always implement a centralized `UpdateDashboard()` function in the main EA file and redirect library-level visual feedback to `Print()` to preserve the on-chart UI stability. Always clean up the chart comment in `OnDeinit` to maintain professionalism.
