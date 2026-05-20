## 2025-05-07 - MQL5 On-Chart Transparency
**Learning:** In non-web environments like MetaTrader, users often feel disconnected from automated logic. Providing a real-time on-chart dashboard transforms the Expert Advisor from a "black box" into a transparent tool, increasing user trust and accessibility.
**Action:** Centralize UI updates in an `UpdateDashboard()` function, use emojis for immediate visual status, and redirect library-level `Comment()` calls to `Print()` to prevent UI flickering and overwrites.
