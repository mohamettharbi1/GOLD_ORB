## 2025-05-14 - Expert Advisor Dashboard & Flickering Prevention

**Learning:** In MQL5 development, multiple library calls to 'Comment()' lead to dashboard flickering and visual instability. Reserving 'Comment()' exclusively for a central dashboard function in the main EA while redirecting library logs to 'Print()' (Terminal/Journal) ensures a professional and stable UX.

**Action:** Always replace 'Comment()' calls in included libraries with 'Print()' and maintain a single 'UpdateDashboard()' call in the main EA's 'OnTick' and 'OnInit' handlers.

## 2025-05-14 - MQL5 Risk Management UX

**Learning:** Critical risk management state changes (like drawdown halts or loss streak stops) must be explicitly communicated via the UI. "Silent halts" frustrate users. Using high-visibility emojis (📈, 📉, ❌, ✅) in on-chart comments provides immediate status awareness.

**Action:** Integrate a 'last_event' tracker that specifically captures and displays the reason for trading halts or recovery activations in the on-chart dashboard.
