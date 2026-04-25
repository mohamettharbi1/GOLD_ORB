## 2025-05-22 - MQL5 On-Chart Dashboard Stability
**Learning:** In MQL5, library-level calls to `Comment()` can overwrite or cause flickering in a centralized EA dashboard. Additionally, dashboards should always be cleared in `OnDeinit` to maintain a clean chart environment.
**Action:** Redirect library feedback to `Print()` and ensure `Comment("")` is called in `OnDeinit`.
