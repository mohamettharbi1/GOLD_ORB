## 2025-05-14 - [Centralized On-Chart Dashboard for MQL5]
**Learning:** In MQL5, the `Comment()` function is a shared resource. If multiple modules or libraries call it, the chart output will flicker or be overwritten. Additionally, comments persist even after an EA is removed unless explicitly cleared.
**Action:** Always redirect library-level feedback from `Comment()` to `Print()` and implement a centralized `UpdateDashboard()` function. Ensure `OnDeinit()` calls `Comment("")` to maintain a clean chart environment.
