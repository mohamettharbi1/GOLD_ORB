# Palette Journal

## 2025-05-15 - On-Chart Transparency for Trading Bots
**Learning:** In MQL5 Expert Advisors, the 'Experts' log is often buried and overlooked by traders. Relying solely on it for critical state changes (like drawdown halts) creates a "black box" experience that can lead to user confusion and distrust.
**Action:** Always implement a centralized on-chart dashboard using `Comment()` or graphical objects to provide immediate, visual feedback on the bot's health and last events.
