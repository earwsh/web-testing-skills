---
name: web-e2e-test
description: Generate and run end-to-end browser tests of complete user journeys on a website/platform. Use when user asks for تست سرتاسری / E2E.
---

# Web E2E Test

Test full user journeys across the real site, like a real user.

## Workflow

1. Inspect the project for existing Playwright setup and the dev-server command; start the site if needed.
2. Pick key journeys (e.g. signup → login → main action → logout; browse → cart → checkout). Confirm the list with the journey names in your report.
3. Write one Playwright test per journey using role/text locators and web-first assertions; reuse a login fixture/`storageState` for authenticated journeys.
4. Give every test isolated data (unique user/item per test) so order and parallelism don't matter.
5. Wait for `networkidle`/expected UI states; never sleep.
6. Run the journeys; on failure capture screenshot, trace, and console/network errors.
7. Report: journeys covered, pass/fail, duration, and failure evidence.

## Rules

- Test behavior a user sees, not implementation.
- Keep locators resilient to UI copy/layout changes.
- A journey test must pass when run alone (`--grep`) and in the full suite.
