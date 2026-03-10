## 2024-03-21 - [Centralized Chart Dashboards in MQL5]
**Learning:** In MQL5 Expert Advisors, multiple calls to `Comment()` from different modules or libraries will overwrite each other, causing the on-chart display to flicker or only show the most recent message.
**Action:** Centralize all on-chart feedback into a single `UpdateDashboard()` function in the main EA file and replace transient `Comment()` calls in included libraries with `Print()` to ensure the primary dashboard remains persistent and readable.
