---
name: web-cross-browser-test
description: Run website tests across Chromium, Firefox, and WebKit/Safari via Playwright projects. Use when user asks for تست چندمرورگری / سازگاری مرورگر.
---

# Web Cross-Browser Test

Prove the site works in more than one browser engine.

## Workflow

1. Inspect the Playwright config; ensure `projects` include `chromium`, `firefox`, and `webkit` devices.
2. Select the core test set to run cross-browser (smoke + main journeys, not necessarily the whole suite).
3. Run the same tests per browser project:
   - `npx playwright test --project=chromium`
   - `npx playwright test --project=firefox`
   - `npx playwright test --project=webkit`
4. Compare results per browser; for browser-only failures capture screenshot/trace and note the likely cause (unsupported API/CSS, engine quirks).
5. Report a browser × test matrix with pass/fail and divergence notes.

## Rules

- Same assertions for every browser; any browser conditionals must be justified in the report.
- Don't silently skip WebKit/Firefox failures as "known issues" without evidence.
- Keep the cross-browser set small and fast (core flows) so it can gate CI.
