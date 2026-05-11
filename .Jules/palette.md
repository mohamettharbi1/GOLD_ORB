# Palette Journal

## 2025-05-07 - Necessity of on-chart transparency
**Learning:** In MQL5 Expert Advisors, users often feel blind to the internal state (risk management, indicator signals). Centralized on-chart dashboards significantly improve trust and usability.
**Action:** Always implement a `UpdateDashboard` function that uses `Comment()` to display key metrics and state.

## 2025-05-07 - Avoiding dashboard flicker
**Learning:** Library-level `Comment()` calls (like in `Trade.mqh`) overwrite the main EA dashboard, causing flickering or permanent loss of status info.
**Action:** Redirect library-level feedback to `Print()` to preserve the main dashboard.
