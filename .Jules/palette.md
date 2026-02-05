## 2025-05-14 - Centralized UI Feedback in MQL5
**Learning:** In MQL5 development, using `Comment()` across multiple include files leads to flickering or overwriting of chart feedback. Centralizing all visual feedback into a single `UpdateDashboard()` function called in `OnTick()` ensures a stable and professional UX.
**Action:** Always implement a centralized dashboard function and remove direct `Comment()` calls from library files.
