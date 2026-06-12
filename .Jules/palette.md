# Palette's UX Journal - GOLD_ORB

This journal tracks critical UX and accessibility learnings discovered during the enhancement of the GOLD_ORB Expert Advisor.

## 2026-06-11 - Dashboard Transparency
**Learning:** In MQL5 Expert Advisors, the absence of an on-chart dashboard creates a "black box" experience where users are unsure of the system's internal state (e.g., if it's halted due to drawdown). Centralized status reporting improves trust and usability.
**Action:** Always implement a clear `Comment()` based dashboard for critical status information and redirect library-level feedback to the Experts log to avoid flickering.
