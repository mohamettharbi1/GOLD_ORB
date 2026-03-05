# Palette's Journal - GOLD_ORB UX Improvements

## 2025-05-14 - Centralizing Chart Feedback
**Learning:** In MQL5, multiple calls to `Comment()` from different modules or libraries will overwrite each other, causing a flickering effect or leading to "silent" states where important information is missed. To provide a stable and reliable dashboard, all chart feedback must be centralized into a single update function in the main EA.
**Action:** Replace `Comment()` calls in include libraries with `Print()` for logging, and use a dedicated `UpdateDashboard()` function in the main EA for on-chart UI.

## 2025-05-14 - Preventing Silent Trading Halts
**Learning:** Risk management features that halt trading (like drawdown limits or loss streaks) can frustrate users if they happen "silently." A user seeing no trades might assume a bug instead of a safety feature.
**Action:** Always provide clear, persistent visual indicators on the chart dashboard when the EA's state changes from "Active" to "Halted" due to risk constraints.
