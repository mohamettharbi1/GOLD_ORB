## 2025-05-15 - [MQL5 Dashboard Conflict Management]
**Learning:** In MQL5, using `Comment()` in shared libraries (like `Trade.mqh`) causes visual flickering or overwriting of the main EA's dashboard. A better UX pattern is to reserve `Comment()` exclusively for the main EA's UI and use `Print()` for library-level logging.
**Action:** Replace all `Comment()` calls in include files with `Print()` to ensure the main on-chart dashboard remains stable and visible.

## 2025-05-15 - [EA Status Feedback]
**Learning:** For trading bots, "silent halts" (where the EA stops trading due to risk limits without telling the user why) are a major UX failure. Explicitly tracking the "last event" (e.g., '❌ Drawdown Limit Hit!') and displaying it on-chart prevents user confusion.
**Action:** Implement a `last_event` global string and integrate it into risk management and trade execution modules to provide immediate visual feedback.

## 2025-05-15 - [MQL5 UI Lifecycle]
**Learning:** On-chart dashboards created with `Comment()` persist even after the EA is removed from the chart, which is unprofessional and confusing for users.
**Action:** Always implement an `OnDeinit` handler that calls `Comment("")` to ensure a clean chart state after the EA is removed.
