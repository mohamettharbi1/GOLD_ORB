## 2025-05-07 - Centralized On-Chart Dashboard in MQL5
**Learning:** In MQL5 Expert Advisors, multiple calls to `Comment()` across different libraries/classes conflict and overwrite each other, leading to a flickering or broken UI. High-visibility on-chart transparency is critical for user trust in "black-box" trading systems.
**Action:** Centralize UI updates in the main EA file and redirect library-level feedback (like order confirmation) to `Print()` (Expert Log) to preserve the main dashboard's stability. Use emojis to provide immediate visual status cues (✅, ❌, 🚀).
