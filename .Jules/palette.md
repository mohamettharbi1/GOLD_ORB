## 2025-05-07 - MQL5 Dashboard Transparency
**Learning:** In non-web environments like MetaTrader, users often feel disconnected from the automated logic of an Expert Advisor. Providing a centralized, on-chart dashboard (using `Comment()`) with real-time status and event logs significantly reduces the "black box" feeling and improves user trust.
**Action:** Always implement a centralized dashboard in MQL5 EAs that summarizes account health (balance, drawdown) and the most recent system event, while suppressing library-level `Comment()` calls that cause flickering.
