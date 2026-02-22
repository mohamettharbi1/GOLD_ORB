## 2025-05-14 - [Real-time on-chart EA Dashboard]
**Learning:** For MetaTrader 5 Expert Advisors, providing immediate visual feedback on operational status (Active vs. Halted) and account metrics via the `Comment()` function is a critical UX pattern. It prevents "silent halts" and reduces the need for users to dig through expert logs.
**Action:** Always centralize chart feedback in an `UpdateDashboard()` function and call it at the end of `OnInit` and `OnTick`. Use emojis to make status changes visually distinct at a glance.
