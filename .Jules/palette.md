## 2025-05-07 - On-Chart Transparency in MQL5
**Learning:** In automated trading systems (Expert Advisors), providing real-time on-chart feedback is crucial for user trust. Without it, the EA feels like a "black box," and users may think it's broken when it stops trading due to risk management rules.
**Action:** Always implement a centralized `UpdateDashboard()` function using `Comment()` that displays current status, risk metrics (drawdown), and the last significant event.

## 2025-05-07 - UI Resource Contention in MetaTrader
**Learning:** The MQL5 `Comment()` function is a shared global resource for displaying text on a chart. If both the main EA and its included libraries (e.g., `Trade.mqh`) use `Comment()`, they will overwrite each other, causing flickering or loss of information.
**Action:** Redirect library-level feedback (like order confirmations) to the Expert log using `Print()` and reserve `Comment()` for the main EA's centralized dashboard.
