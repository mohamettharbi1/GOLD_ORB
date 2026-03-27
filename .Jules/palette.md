## 2026-03-27 - [On-Chart Dashboard for EA Status]
**Learning:** In MQL5 Experts, providing immediate on-chart feedback (Status, Balance, Drawdown) significantly reduces user anxiety during automated trading and prevents "silent halts" when risk management rules are triggered.
**Action:** Always implement a real-time dashboard using `Comment()` to surface internal state changes (e.g., drawdown hits, loss streaks) that would otherwise be invisible to the user.
