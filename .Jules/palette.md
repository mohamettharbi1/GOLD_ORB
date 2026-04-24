## 2025-05-14 - Centralized MQL5 Dashboard Pattern
**Learning:** In MQL5, the `Comment()` function is a global chart property. If multiple modules or libraries call `Comment()`, they will overwrite each other, leading to screen flickering and loss of information. To maintain a stable on-chart dashboard, library-level feedback should be redirected to `Print()` (which logs to the 'Experts' tab), leaving the `Comment()` space exclusively for a centralized dashboard managed by the main Expert Advisor.

**Action:** When building MQL5 Expert Advisors, implement a single `UpdateDashboard()` function in the main file and ensure all included libraries use `Print()` or return status codes instead of calling `Comment()` directly.

## 2025-05-14 - MQL5 Status Visuals and Feedback
**Learning:** Algorithmic trading bots often operate as "black boxes," which can be stressful for users. Adding an on-chart status indicator using emojis (e.g., ✅ for Active, ❌ for Halted, 🚀 for Order Placed) provides immediate, glanceable feedback that improves the user's sense of control and understanding of the system's state.

**Action:** Always include a "Status" and "Last Event" field in on-chart dashboards for trading bots to communicate state changes (like risk halts or recoveries) clearly.

## 2025-05-14 - MQL5 Initialization Correctness
**Learning:** The `OnInit()` function in MQL5 must return an integer status code (like `INIT_SUCCEEDED`). Returning a string message, even if supported by some older compilers or interpreted loosely, is semantically incorrect and can lead to initialization failures in modern MetaTrader 5 environments.

**Action:** Ensure `OnInit()` always returns `INIT_SUCCEEDED` or an appropriate error code, and use on-chart comments or log messages for human-readable initialization status.
