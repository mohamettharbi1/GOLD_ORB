## 2026-04-11 - Real-time On-chart Dashboard for MQL5 EAs
**Learning:** Traders often experience "silent halts" where an EA stops trading due to risk management without clear feedback. A real-time on-chart dashboard using `Comment()` significantly improves transparency and trust.
**Action:** Always include a 'Status' indicator (Active ✅/Halted ❌) and a 'Last Event' log in the dashboard. Ensure `OnDeinit` clears the comment to maintain chart professionalism.
