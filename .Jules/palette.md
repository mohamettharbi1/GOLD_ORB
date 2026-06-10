## 2025-05-14 - Visual Transparency in MQL5
**Learning:** In non-web environments like MetaTrader, Expert Advisors often run as a "black box," leaving users uncertain about the system's internal state (e.g., why trades aren't firing or if drawdown limits are hit). Providing a real-time on-chart dashboard is the MQL5 equivalent of accessible status indicators and ARIA live regions.
**Action:** Always implement a centralized on-chart dashboard using the `Comment()` function to provide immediate visual feedback on system health and recent events.
