# Palette UX Journal - GOLD_ORB

## 2025-05-23 - EA Dashboard Transparency
**Learning:** In MQL5 Expert Advisors, providing real-time on-chart transparency (via `Comment()`) is critical for a good user experience. Without it, the EA acts as a "black box," forcing users to dig through terminal logs to understand its current state or why trades aren't being executed.
**Action:** Always implement a centralized on-chart dashboard showing key metrics (balance, drawdown) and the last significant event. Use emojis for quick visual status checks. Redirect library-level UI feedback to logs to prevent dashboard flickering.
