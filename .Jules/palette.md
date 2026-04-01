## 2026-04-01 - [MQL5 On-Chart Dashboard UX]
**Learning:** In MQL5 Expert Advisors, providing a real-time on-chart dashboard using `Comment()` significantly improves user trust by eliminating "silent halts" (e.g., when risk management stops trading). Visual indicators like emojis and explicit status messages (Active/Halted) bridge the gap between back-end logic and user awareness. Always ensure dashboard cleanup in `OnDeinit` to maintain professional chart state.
**Action:** Always implement a centralized `UpdateDashboard` function and use `OnDeinit` for UI cleanup in future MQL5 projects.
