## 2025-05-07 - On-chart Transparency in MQL5
**Learning:** In non-web trading environments like MetaTrader, users often feel blind to the internal state of an Expert Advisor (EA). Providing a real-time, on-chart dashboard via the `Comment()` function significantly reduces the "black box" feeling and improves trust by making risk management and trade status visible.
**Action:** Always implement a centralized on-chart dashboard in MQL5 EAs that summarizes critical state information (Status, Balance, Drawdown, and Last Event), and ensure library-level messages don't overwrite it.
