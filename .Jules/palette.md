## 2025-05-07 - MQL5 Dashboard Conflict Management
**Learning:** In MQL5 development, the `Comment()` function is a shared resource. Library-level calls to `Comment()` will silently overwrite a main Expert Advisor's centralized dashboard, leading to a flickering or broken UX.
**Action:** When implementing an on-chart dashboard in MQL5, audit all included libraries for `Comment()` calls and redirect them to `Print()` to preserve dashboard integrity while maintaining an audit trail in the Expert logs.
