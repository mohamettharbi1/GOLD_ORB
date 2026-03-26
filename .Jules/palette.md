## 2026-03-26 - On-Chart Visibility Enhancement
**Learning:** Expert Advisors (EAs) that run silently or only log to the "Experts" tab lack immediate user feedback, which can lead to confusion during critical market events. A persistent on-chart dashboard using `Comment()` provides real-time state awareness.
**Action:** Replace distributed `Comment()` calls in library files with `Print()` and consolidate UI output into a single, structured `UpdateDashboard()` function in the main EA file.
