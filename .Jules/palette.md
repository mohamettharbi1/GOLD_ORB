## 2025-05-23 - Centralized On-Chart Dashboard Pattern
**Learning:** In MQL5, the `Comment()` function is global to the chart. If library files or sub-modules use `Comment()` for transient event logging (e.g., "Order Opened"), they will overwrite any existing centralized dashboard.
**Action:** Redirect transient or library-level feedback to the Expert Log using `Print()`, and reserve `Comment()` for a single, centralized dashboard managed by the main EA.
