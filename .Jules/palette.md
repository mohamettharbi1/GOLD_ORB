## 2025-05-14 - Real-time On-Chart Dashboard for MQL5

**Learning:** In MQL5 Expert Advisors, users often experience a "black box" feeling where they don't know if the bot is active or why it stopped trading. Centralizing feedback into a single `UpdateDashboard()` function that uses the `Comment()` function provides a zero-dependency, real-time UI that is highly visible to the trader without cluttering the logs.

**Action:** Always implement a `last_event` string tracker and an `UpdateDashboard()` function called in `OnTick()`. Ensure `OnDeinit()` clears the comment to maintain a clean workspace for the user.
