## 2024-05-23 - Centralized Real-time Dashboard in MQL5
**Learning:** In non-web environments like MetaTrader, on-chart transparency is essential to prevent a "black box" experience. Relying on transient `Comment()` calls or hidden logs makes the system feel opaque and unresponsive to users. Centralizing feedback into a persistent dashboard HUD (Heads-Up Display) with clear status indicators and event logs significantly improves trust and usability.

**Action:** Always implement a dedicated `UpdateDashboard()` pattern in MQL5 Expert Advisors. Use literal emojis for immediate visual status recognition (✅, ❌, 🚀) and ensure that library-level feedback is redirected to `Print()` to avoid overwriting the centralized chart display.
