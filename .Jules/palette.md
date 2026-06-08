## 2025-05-14 - MQL5 Dashboard Transparency
**Learning:** In MQL5 Expert Advisors, users often feel blind to the internal state (like drawdown limits or halted status) unless there is an on-chart dashboard. A simple `Comment()` based dashboard significantly improves trust and accessibility.
**Action:** Use a centralized `UpdateDashboard()` function called at the end of `OnTick()` to provide real-time status updates, and ensure other library calls don't overwrite it.
