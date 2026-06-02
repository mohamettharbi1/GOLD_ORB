## 2025-05-07 - On-chart Transparency for MetaTrader Expert Advisors
**Learning:** In non-web environments like MetaTrader 5, a lack of visual feedback on the chart creates a "black box" experience. Users need real-time transparency into the internal state (Active/Halted), risk metrics (Drawdown), and recent events to trust the automated system.
**Action:** Always implement a centralized on-chart dashboard using the `Comment()` function in the main EA file and redirect library-level feedback (which causes flickering) to the Expert logs.
