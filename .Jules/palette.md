# Palette's UX Journal - GOLD_ORB

This journal records critical UX and accessibility learnings discovered during the enhancement of the GOLD_ORB Expert Advisor.

## 2025-05-23 - [MetaTrader On-Chart Transparency]
**Learning:** In MetaTrader Expert Advisors, the `Comment()` function is a shared global resource. If multiple libraries or modules use it, the UI will flicker or overwrite itself, creating a "black box" experience for the user.
**Action:** Centralize the UI dashboard in the main EA file and redirect library-level feedback to the Expert Log using `Print()` to maintain a stable, informative on-chart interface.
