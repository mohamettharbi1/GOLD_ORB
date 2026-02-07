# Palette's UX Journal - GOLD ORB

## 2025-05-14 - MQL5 Dashboard Implementation
**Learning:** In MQL5 Expert Advisors, the `Comment()` function is the primary way to provide real-time, on-chart feedback. Centralizing this into an `UpdateDashboard()` function ensures a consistent UI and prevents conflicting updates.
**Action:** Use a global `last_event` variable to provide persistent feedback on the most recent automated action, and always call the update function after state changes.

## 2025-05-14 - MQL5 Conditional Safety
**Learning:** MQL5, like C++, requires explicit curly braces for multi-line logic within `if` statements. Failure to do so can lead to silent logic errors where state (like `execute_trade`) is modified on every tick regardless of the condition.
**Action:** Always use curly braces for `if` blocks, even for single statements, to ensure future-proofing and clarity.
