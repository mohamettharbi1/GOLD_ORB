# Palette UX Journal - GOLD_ORB

## 2025-05-23 - Initial UX Observations
**Learning:** MQL5 Expert Advisors often lack real-time feedback on their internal state (e.g., why trading is halted). Users only see the "Expert Advisors" icon in the corner, which doesn't convey risk management status or historical high-water marks.
**Action:** Implement a persistent on-chart dashboard using `Comment()` that provides immediate visual feedback on EA status (Active/Halted), drawdown, and the last significant event.

## 2025-05-23 - On-Chart Dashboard Pattern
**Learning:** A multiline `Comment()` dashboard with emojis provides a high-density, easily scannable interface for traders. Cleaning up this dashboard in `OnDeinit` is critical for maintaining chart professionalism.
**Action:** Standardize the use of `UpdateDashboard()` called on tick and `Comment("")` in `OnDeinit`.
