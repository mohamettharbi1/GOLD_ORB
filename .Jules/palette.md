## 2025-02-25 - Preventing Competing Chart Feedback in MQL5
**Learning:** Using the 'Comment()' function in multiple places (e.g., both in the main EA and in included libraries) causes the on-chart display to flicker or overwrite important status dashboards. Centralizing all chart feedback into a single 'UpdateDashboard()' function is essential for a stable UX.
**Action:** When implementing on-chart dashboards in MQL5, identify and replace secondary 'Comment()' calls in libraries with 'Print()' to ensure the main dashboard remains visible and persistent.
