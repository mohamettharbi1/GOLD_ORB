## 2025-05-23 - [Centralized EA Dashboard]
**Learning:** MQL5 'Comment()' is a shared resource. To avoid a 'black box' user experience, it should be used for a centralized EA dashboard that provides real-time transparency into status, balance, and events.
**Action:** Use 'Comment()' only in the main Expert Advisor for the dashboard, and redirect library-level feedback (like in 'Trade.mqh') to the Expert Log using 'Print()'.
