## 2025-05-22 - [On-Chart Dashboard for Expert Advisors]
**Learning:** In algorithmic trading interfaces (EAs), providing real-time on-chart feedback via `Comment()` is a powerful micro-UX pattern. It prevents "silent failures" where a bot stops trading due to risk management without the user noticing. Using emojis (✅, ❌, 🚀) provides immediate visual status.
**Action:** Always implement a centralized `UpdateDashboard()` function and a `last_event` tracker when working with MetaTrader EAs to enhance transparency and user trust.
