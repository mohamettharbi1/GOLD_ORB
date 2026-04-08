## 2025-05-14 - MQL5 On-Chart Dashboard Pattern
**Learning:** Real-time feedback in MetaTrader 5 Expert Advisors is best achieved using a persistent on-chart dashboard via the `Comment()` function. To prevent UI flickering and maintain a clean state, library-level `Comment()` calls should be replaced with `Print()`, and the dashboard must be cleared in the `OnDeinit()` event handler.
**Action:** Implement a central `UpdateDashboard()` function called from `OnInit` and `OnTick`, use a `last_event` variable for state transitions, and always include `OnDeinit` with `Comment("");`.
