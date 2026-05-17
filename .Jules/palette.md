## 2025-05-07 - On-Chart Transparency for Expert Advisors
**Learning:** Automated trading systems can often feel like a "black box" to users. Providing a centralized on-chart dashboard with clear status indicators (Active/Halted) and event logs (Drawdown Hit, Recovery, Order Placed) significantly improves user trust and operational transparency.
**Action:** When working with MQL5 Expert Advisors, always implement a `Comment()`-based dashboard and redirect conflicting library-level feedback to the Experts log to ensure a stable, flicker-free UI.
