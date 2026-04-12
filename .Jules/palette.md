## 2025-05-22 - Preventing Dashboard Flickering in MQL5
**Learning:** In MQL5, the `Comment()` function overwrites the entire chart text display. When multiple components or libraries call `Comment()`, it leads to severe flickering and makes the user interface unreadable.
**Action:** Reserve `Comment()` exclusively for the main Expert Advisor's dashboard and replace all `Comment()` calls in included libraries or auxiliary modules with `Print()` to ensure a stable and persistent on-chart UI.

## 2025-05-22 - Visual Feedback for "Silent" State Changes
**Learning:** Trading bots often halt execution due to risk management rules (drawdown, loss streaks) without clear feedback, leading to user confusion or "black box" behavior.
**Action:** Implement a 'Last Event' status in the on-chart dashboard that explicitly communicates the reason for state transitions (e.g., "📉 Max Drawdown Hit") to provide immediate operational transparency.

## 2025-05-22 - UI Cleanup in MetaTrader 5
**Learning:** On-chart dashboards created with `Comment()` persist even after an EA is removed or the chart is changed, cluttering the workspace.
**Action:** Always implement the `OnDeinit` event handler with a `Comment("")` call to ensure the chart is professionally cleaned when the Expert Advisor is stopped or removed.
