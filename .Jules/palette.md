## 2025-05-14 - Expert Advisor On-Chart Dashboard
**Learning:** In MQL5, providing real-time visual feedback on the chart (via `Comment()`) is crucial for UX as it prevents the EA from feeling like a "black box," especially when risk management halts trading.
**Action:** Implement a structured dashboard using `StringFormat()` and `Comment()` to display operational status and recent events, ensuring to clear it in `OnDeinit()`.
