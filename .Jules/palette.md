## 2025-05-23 - Expert Advisor On-Chart Transparency
**Learning:** Expert Advisors in MetaTrader 5 often operate as "black boxes" where users cannot see the internal state or reason for inaction. Real-time on-chart feedback via the Comment() function is essential for user trust and accessibility, especially when risk management rules (like drawdown limits) halt trading.
**Action:** Always implement a centralized dashboard in the main Expert Advisor file that reflects system status, balance, and critical events, and ensure library-level UI calls do not overwrite this main display.
