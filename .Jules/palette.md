## 2025-05-14 - Visual Feedback for Algorithmic State Changes
**Learning:** In MQL5 Expert Advisors, algorithmic halts (like drawdown limits or loss streaks) that happen without visual feedback (on-chart comments or alerts) create a "silent failure" experience where the user doesn't know why the EA stopped trading.
**Action:** Always implement a real-time on-chart dashboard using `Comment()` that explicitly states the EA's operational status and the reason for any halts. Ensure `OnDeinit()` clears this dashboard to maintain a clean chart UX.
