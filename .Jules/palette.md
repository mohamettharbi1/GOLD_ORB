## 2025-05-15 - MQL5 On-Chart Dashboard Best Practices
**Learning:** In MQL5 Expert Advisors, on-chart dashboards created with `Comment()` persist even after the EA is removed. For a professional UX, they must be explicitly cleared in the `OnDeinit` event handler. Additionally, using Unicode emojis in the source code transitions the file to UTF-8, which requires care with line-ending normalization.
**Action:** Always implement `OnDeinit` with `Comment("")` when using on-chart feedback. Use `DoubleToString(val, 2)` for clean numeric display.
