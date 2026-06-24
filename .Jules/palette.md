## 2025-05-23 - The "Black Box" Problem in Algorithmic Trading
**Learning:** Users often find Expert Advisors (EAs) intimidating because they lack real-time feedback on their internal state (Active/Halted, Drawdown, Last Event). Without an on-chart dashboard, the EA feels like a "black box," leading to user anxiety or incorrect assumptions about why trades aren't happening.
**Action:** Always implement a centralized `Comment()` dashboard in MQL5 to provide immediate visual feedback on system status and risk management states.
