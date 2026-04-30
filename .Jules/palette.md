## 2025-01-24 - On-chart Dashboard Stability
**Learning:** In MetaTrader 5, multiple calls to `Comment()` from different modules (e.g., libraries vs. main EA) will overwrite each other, causing the dashboard to flicker or show incomplete information. Centralizing status updates into a single variable and redirecting library feedback to `Print()` is essential for a stable UI.
**Action:** Always check included trade libraries for `Comment()` calls and redirect them to `Print()` when implementing a centralized on-chart dashboard.

## 2025-01-24 - Resource Cleanup in MQL5
**Learning:** Visual elements created with `Comment()` persist on the chart even after the Expert Advisor is removed or the chart period is changed, which can confuse users.
**Action:** Implement the `OnDeinit` event handler to clear chart comments with `Comment("");` to ensure a clean exit.
