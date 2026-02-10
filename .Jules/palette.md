## 2026-02-10 - [EA Status Feedback]
**Learning:** Expert Advisors (EAs) that halt trading due to risk management triggers without clear on-chart feedback create a "broken" user experience. Centralizing status updates in a dedicated dashboard function and fixing silent logic bugs (like unconditional halts) significantly improves trust and usability.
**Action:** Always implement a real-time on-chart dashboard (e.g., using MQL5 'Comment()') to communicate the EA's internal state and any risk-induced halts to the user.
