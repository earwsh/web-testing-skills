---
name: web-ui-test
description: Generate and run UI tests for website screens (elements, states, interactions, labels). Use when user asks for تست رابط کاربری / UI تست.
---

# Web UI Test

Verify individual screens and their elements behave as designed.

## Workflow

1. Start/locate the site; wait for `networkidle` on dynamic pages.
2. For each screen in scope, enumerate visible elements: headings, buttons, inputs, links, icons, tables.
3. Write Playwright tests asserting:
   - Elements exist with correct accessible names/labels (`getByRole`, `getByLabel`).
   - Clicking/filling triggers the expected visible change (navigation, modal, message).
   - States render correctly: empty, loading, error, disabled, selected.
   - Form validation messages appear next to the right field.
4. Capture a screenshot per screen as evidence; note overlaps, clipped text, or missing labels as findings.
5. Run the UI suite and report per screen: elements checked, interactions, pass/fail, visual defects found.

## Rules

- Test through accessible names first; CSS selectors only as fallback.
- Assert visible outcomes, not DOM structure details.
- Keep one screen per test file/describe block for readable failures.
