## 2024-05-22 - On-Chart Dashboards for MQL5
**Learning:** In MQL5 Expert Advisors, on-chart feedback using `Comment()` is a powerful UX tool for transparency. Without it, state changes like risk-management halts are "silent" and confusing to users. Adding emojis (✅, ❌, 🚀, 📉) provides immediate visual status cues.
**Action:** Always include a centralized `UpdateDashboard()` function and an `OnDeinit` cleanup (`Comment("")`) in MQL5 projects to maintain professional UX and chart cleanliness.
