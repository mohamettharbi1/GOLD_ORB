## 2025-05-15 - MQL5 On-Chart Dashboard UX
**Learning:** In MQL5, using the `Comment()` function in libraries (like `Trade.mqh`) can lead to "silent" UI flickering where library-level messages (e.g., "order opened") overwrite the main EA's status dashboard.
**Action:** Centralize chart feedback in the main EA file and replace library-level `Comment()` calls with `Print()` to ensure a persistent and stable on-chart HUD.
