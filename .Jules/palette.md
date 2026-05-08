## 2025-05-07 - MQL5 Chart Dashboard Transparency
**Learning:** In MQL5 Expert Advisors, using `Comment()` for the main dashboard can be easily disrupted by library-level `Comment()` calls in standard or custom include files (like `Trade.mqh`), leading to flickering and a "black box" feel.
**Action:** Centralize UI updates in the main EA file and patch library files to use `Print()` for transactional logs instead of `Comment()`. This ensures the on-chart dashboard remains stable and acts as the single source of truth for the user.
