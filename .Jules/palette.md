## 2024-05-23 - [Centralized Chart Feedback]
**Learning:** In MQL5 development, centralizing chart feedback into a single `UpdateDashboard()` function prevents multiple modules from competing for the `Comment()` area, which causes flickering and inconsistent information.
**Action:** Always use a global state variable (like `last_event`) to track actions across modules and display them in a unified dashboard called at the end of the `OnTick` handler.
