# Palette's UX Journal - GOLD_ORB

## 2025-05-14 - [Initial UX Assessment]
**Learning:** The Expert Advisor lacked any on-chart visual feedback, leading to "silent halts" when risk management thresholds were met. This creates confusion for the user who might think the EA is broken when it's actually working as intended to protect capital.
**Action:** Implement an on-chart dashboard using `Comment()` to provide real-time status updates and a `last_event` log to track recent actions.
