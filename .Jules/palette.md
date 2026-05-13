## 2025-05-07 - [EA Dashboard Transparency]
**Learning:** In MQL5 Expert Advisors, users often feel like they are operating a "black box" if there's no on-chart feedback. Centralizing status, drawdown, and event logs via the `Comment()` function provides immediate operational transparency and improves trust in the bot's logic.
**Action:** Always implement a centralized dashboard in EAs, and ensure library-level `Comment()` calls are redirected to `Print()` to avoid UI flickering or overwriting.
