## 2024-05-24 - On-Chart Dashboard Flicker Prevention in MQL5
**Learning:** In MQL5 Expert Advisors, calling `Comment()` from different modules or libraries (like `Trade.mqh`) causes the on-chart dashboard to flicker or be overwritten by transient status messages. Centralizing UI feedback into a single `UpdateDashboard()` function in the main EA and replacing library-level `Comment()` calls with `Print()` ensures a stable and professional user interface.
**Action:** Always move library-level transient feedback to `Print()` and consolidate the on-chart dashboard logic into the main EA's `OnTick` handler.

## 2024-05-24 - MQL5 Scope and Declaration Order
**Learning:** MQL5, like C++, requires variables and functions to be declared before they are used. Defining a dashboard function at the top of the file that references global variables declared later results in a compilation error.
**Action:** Ensure that all global variables used by the dashboard or other utility functions are declared before the function definitions, typically at the top of the global scope area.
