## 2025-05-07 - On-chart Transparency in MQL5
**Learning:** In MQL5 trading robots, users often experience a "black box" feeling. Providing a real-time on-chart dashboard using `Comment()` significantly improves trust and usability by making the system's internal state (status, drawdown, last event) visible at a glance.
**Action:** Always implement a centralized dashboard in the main EA file and ensure that library-level `Comment()` calls are redirected to `Print()` to avoid visual flickering or overwriting.
