## 2025-05-14 - [Initial UX Assessment]
**Learning:** For MQL5 Expert Advisors, the primary user interface is the on-chart dashboard. "Silent halts" (where the EA stops trading without explanation) lead to user confusion.
**Action:** Always implement a status-aware dashboard using `Comment()` that explicitly communicates risk management states and trade execution feedback.
