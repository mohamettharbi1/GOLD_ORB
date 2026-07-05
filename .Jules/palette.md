## 2025-05-23 - MetaTrader On-Chart Transparency
**Learning:** In the context of MetaTrader Expert Advisors, users often feel blind if they only see a price chart. An on-chart dashboard using `Comment()` provides immediate "heartbeat" feedback, transforming a black box into a transparent tool.
**Action:** Always implement a centralized dashboard in EAs, and ensure library-level feedback (like `Trade.mqh`) is redirected to the Expert log (`Print`) to avoid overwriting the main dashboard.
