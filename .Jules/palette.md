## 2025-05-14 - MQL5 On-Chart Dashboard UX
**Learning:** In MQL5 Expert Advisors, on-chart visual feedback via `Comment()` is highly effective for transparency, but must be paired with an `OnDeinit` handler that clears the comment to maintain chart professionalism when the EA is removed.
**Action:** Always implement `OnDeinit` to call `Comment("")` whenever using chart comments for dashboards.

## 2025-05-14 - Preventing Silent Trading Halts
**Learning:** Risk management modules that can halt trading (e.g., drawdown limits or loss streaks) should always provide immediate, persistent visual feedback (like a "Halted ❌" status) to prevent user confusion during periods of inactivity.
**Action:** Integrate a `last_event` or `status` variable into the UI that explicitly communicates why trading has paused.
