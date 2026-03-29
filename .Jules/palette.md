
## 2026-03-29 - [On-Chart Dashboard for MQL5 EAs]
**Learning:** In MQL5 Expert Advisors, the `Comment()` function is the most direct and effective way to provide real-time UI feedback (a dashboard) to the user. To prevent "silent halts" and provide delight, a "Last Event" status variable with emojis (✅, ❌, 🚀) significantly improves the user's understanding of the EA's internal state. It is critical to use `OnDeinit` to clear these comments to leave the user's chart clean when the EA is removed.
**Action:** Always implement a centralized `UpdateDashboard()` function called from both `OnInit` and `OnTick`, and ensure a corresponding cleanup in `OnDeinit`.
