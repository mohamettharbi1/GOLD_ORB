# Palette's Journal - GOLD_ORB

## 2024-05-23 - Centralized Dashboard Pattern in MQL5
**Learning:** In MQL5 development, using multiple 'Comment()' calls across different modules causes UI flickering and overwrites, as each call replaces the entire chart comment area. Centralizing all feedback into a single 'UpdateDashboard()' function called at the end of 'OnTick' ensures a stable and professional UI.
**Action:** Always create a dedicated 'UpdateDashboard' function and remove 'Comment' calls from library/include files to prevent UI contention.
