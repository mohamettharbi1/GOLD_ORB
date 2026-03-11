## 2025-05-14 - MQL5 On-Chart Dashboard UX
**Learning:** In MetaTrader 5 Expert Advisors, multiple calls to `Comment()` from different modules/libraries will overwrite each other, causing the UI to flicker or disappear. To maintain a persistent on-chart dashboard, all UX feedback should be centralized into a single `UpdateDashboard()` function, and library-level `Comment()` calls should be replaced with `Print()` to the log.
**Action:** Centralize chart UI updates into a dedicated function and audit included libraries for conflicting `Comment()` calls when implementing on-chart displays.

## 2025-05-14 - MQL5 Lifecycle and UX Feedback
**Learning:** Providing explicit feedback for 'silent' state changes (like risk-management halts) via a `last_event` variable significantly improves user trust. Also, ensuring `OnInit` returns standard status codes (`INIT_SUCCEEDED`) and `OnDeinit` cleans up the UI (`Comment("")`) is essential for a professional and accessible MQL5 tool.
**Action:** Always implement `last_event` tracking for background logic and ensure proper initialization/cleanup of chart-based UI elements.
