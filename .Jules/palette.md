## 2025-05-14 - MQL5 On-Chart Dashboard and Logic Stabilization
**Learning:** In MQL5 development, silent failures or state changes (like risk-management halts) are a major UX hurdle. Providing real-time, emoji-enhanced feedback via the `Comment()` function significantly improves trust and transparency. Also, `OnInit` must return `INIT_SUCCEEDED` (int) and not a string to avoid compilation errors.
**Action:** Always implement a centralized `UpdateDashboard()` function called from `OnInit` and `OnTick`, and ensure `OnDeinit` clears it. Use `last_event` strings to communicate state transitions.
