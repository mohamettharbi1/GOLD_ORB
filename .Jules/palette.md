## 2024-04-04 - MQL5 On-Chart Dashboard Micro-UX
**Learning:** In MQL5 Expert Advisors, state changes (like risk-management halts) are often silent, leading to user confusion. Providing a real-time on-chart dashboard using `Comment()` with emojis and account metrics significantly improves transparency and trust.
**Action:** Always implement a `UpdateDashboard()` function that is called after state-altering events and on every tick to provide immediate visual feedback.

## 2024-04-04 - MQL5 Lifecycle Cleanup
**Learning:** On-chart visual elements created via `Comment()` persist even after the Expert Advisor is removed from the chart, cluttering the user's workspace.
**Action:** Always implement `OnDeinit(const int reason)` and call `Comment("")` to ensure a clean exit.
