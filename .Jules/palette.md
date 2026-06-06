## 2025-05-14 - Importance of On-Chart Transparency in MQL5
**Learning:** In MQL5 Expert Advisors, users often feel disconnected from the automated logic (the "black box" problem). Providing a real-time on-chart dashboard via `Comment()` significantly improves trust and accessibility by making the bot's internal state visible at a glance.
**Action:** Always implement a centralized dashboard in the main EA file and redirect library-level feedback to the Expert log to maintain a clean and informative UI.
