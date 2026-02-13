## 2025-05-15 - [On-Chart Dashboard for EAs]
**Learning:** For trading bots (EAs), a 'silent halt' where the bot stops trading without visual feedback is a major UX failure. Centralizing status and event tracking into an on-chart dashboard using 'Comment()' significantly improves user confidence.
**Action:** Always implement a status dashboard with a 'last_event' tracker to communicate logic-driven state changes (like risk halts) to the user.
