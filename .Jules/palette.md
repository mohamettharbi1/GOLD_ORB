## 2025-03-14 - Centralized Dashboard Pattern
**Learning:** Centralizing on-chart feedback into a single UpdateDashboard function prevents flickering and ensures consistency across different Expert Advisor modules.
**Action:** Always implement a single UI refresh point in Expert Advisors to manage the Comment area.

## 2025-03-14 - MQL5 Bracing and Risk Logic
**Learning:** MQL5 requires explicit curly braces for multi-statement if blocks; reliance on indentation led to a critical bug where trading was halted unconditionally.
**Action:** Audit all conditional statements in MQL5 for proper bracing, especially in risk management modules.
