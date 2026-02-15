## 2024-05-14 - [MQL5 On-Chart Dashboard]
**Learning:** In MQL5 development, users often lack immediate feedback on the EA's internal state (e.g., why it stopped trading). Using the `Comment()` function to provide a real-time, emoji-enhanced dashboard significantly improves the user experience by making the EA's status transparent.
**Action:** Always implement a centralized `UpdateDashboard()` function that reflects key risk management states and the last significant event.
