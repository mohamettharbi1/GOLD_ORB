## 2025-05-14 - Real-time On-Chart Feedback for EAs
**Learning:** In MetaTrader 5 Expert Advisors, "silent" operation where the bot halts or executes trades without immediate visual feedback leads to a poor user experience. Users need to know exactly why the bot is active or halted and what the most recent action was without checking the 'Experts' log tab.
**Action:** Always implement a central `UpdateDashboard()` function using `Comment()` to provide a persistent, emoji-enhanced status overlay on the chart, tracking key metrics and the `last_event` state.
