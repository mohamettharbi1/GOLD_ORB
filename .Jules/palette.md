## 2026-06-11 - Dashboard Transparency
**Learning:** In MQL5 Expert Advisors, using `Comment()` for transient messages (like trade results) overwrites the entire on-chart display, leading to a "black box" user experience where persistent status information is lost.
**Action:** Centralize the on-chart dashboard in the main EA file and redirect library-level feedback to the Expert logs via `Print()`.
