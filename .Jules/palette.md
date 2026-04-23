## 2025-05-15 - Centralized UI Feedback in MQL5
**Learning:** In MQL5 Expert Advisors, using `Comment()` in library-level trade functions creates a "flickering" UI and overwrites the main dashboard. Centralizing all visual feedback into a single `UpdateDashboard()` function that is called at the end of `OnTick` provides a much smoother and more professional user experience.
**Action:** Always redirect library-level feedback to `Print()` and reserve `Comment()` for a centralized dashboard in the main EA file.
