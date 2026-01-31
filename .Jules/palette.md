## 2025-05-14 - [MQL5 Dashboard Pattern]
**Learning:** For terminal-based trading interfaces like MetaTrader 5, the 'Comment()' function serves as the primary real-time HUD (Heads-Up Display). Users are often "blind" to the EA's internal state unless explicitly communicated.
**Action:** Always implement a centralized 'UpdateDashboard()' function called on every tick, and include a 'last_event' tracker to provide historical context for recent automated actions.

## 2025-05-14 - [MQL5 CRLF Sensitivity]
**Learning:** MQL5 development environments often default to CRLF line endings. Tools using patch-based diffs must be sensitive to this or they will fail to match search blocks.
**Action:** Use 'cat -A' to verify line endings before complex multi-line replacements, or prefer smaller, more targeted search blocks.
