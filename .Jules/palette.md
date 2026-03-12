## 2025-05-15 - [MQL5 Expert Advisor UX Dashboard]
**Learning:** In MQL5 Expert Advisors, users often suffer from "silent halts" where the bot stops trading due to risk management (drawdown, loss streaks) without clear visual feedback on the chart. Centralizing state changes into a `last_event` string and rendering it via a chart `Comment()` dashboard significantly improves transparency and trust.
**Action:** Always implement a centralized `UpdateDashboard()` function and a `last_event` tracker in MQL5 projects to provide real-time operational feedback.

## 2025-05-15 - [MQL5 Environment Robustness]
**Learning:** MQL5 `OnInit` must return an integer status (like `INIT_SUCCEEDED`) for proper platform integration, yet many community-developed EAs incorrectly use strings or return nothing, leading to unstable initialization. Additionally, using `Comment("")` in `OnDeinit` is essential for a clean UX when the EA is removed.
**Action:** Verify and correct event handler signatures and return types during UX audits to ensure the platform and dashboard interact smoothly.
