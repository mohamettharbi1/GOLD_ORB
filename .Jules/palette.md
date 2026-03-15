# Palette UX Journal

Critical UX/accessibility learnings for the GOLD_ORB Expert Advisor project.

## 2025-05-14 - MQL5 UX Feedback Patterns
**Learning:** For MQL5 Expert Advisors, the `Comment()` function is the primary mechanism for real-time on-chart dashboards. It avoids the complexity of MQL5 GUI objects while providing high-value status updates.
**Action:** Use `Comment()` combined with `StringFormat()` to provide clear, multi-line status feedback (Active/Halted, Balance, Drawdown, Last Event) in MetaTrader EAs.

## 2025-05-14 - MQL5 Initialization Constraints
**Learning:** The `OnInit()` function in MQL5 must return an integer status code (e.g., `INIT_SUCCEEDED`). Attempting to return a string message causes a compilation error.
**Action:** Ensure `OnInit()` always returns a valid integer status code, and use the dashboard or `Print()` for initialization messages.
