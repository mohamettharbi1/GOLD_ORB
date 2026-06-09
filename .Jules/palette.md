## 2025-05-14 - Centralized On-Chart Transparency
**Learning:** The lack of on-chart transparency in MQL5 EAs can lead to a "black box" experience for users. Centralizing feedback via a persistent dashboard while redirecting library-level noise to logs improves both visibility and trust.
**Action:** Always implement a centralized `Comment()` dashboard in the main EA file and ensure included libraries use `Print()` for transient status updates.
