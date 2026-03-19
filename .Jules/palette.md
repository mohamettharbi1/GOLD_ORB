## 2025-05-14 - Prevent Dashboard Flickering in MQL5
**Learning:** In MetaTrader 5, the 'Comment()' function displays text in the top-left corner of the chart. If multiple parts of the code (e.g., the main EA and included libraries) call 'Comment()', they overwrite each other, causing the dashboard to flicker or show partial information.
**Action:** Replace 'Comment()' calls in library files with 'Print()' to send logs to the expert tab, and reserve 'Comment()' exclusively for the main EA's dashboard to ensure a stable, real-time UI.
