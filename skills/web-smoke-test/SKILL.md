---
name: web-smoke-test
description: Create and run a fast smoke test suite covering only critical website paths as a deploy gate. Use when user asks for تست اسموک / smoke test.
---

# Web Smoke Test

A shallow, fast check that the build is alive on its critical paths.

## Workflow

1. Identify critical paths only (typically 3–7): home page loads, login works, main listing/search works, core action (e.g. add-to-cart / submit form), health endpoint if any.
2. Implement them as a small Playwright suite reusing the project config; each test asserts only that the path completes (status OK, key element visible, no fatal console errors).
3. Keep the whole suite to a few minutes: no exhaustive cases, no slow data setup.
4. Run it; any failure = build is NOT deployable. Capture screenshot/trace for the failing path.
5. Report: paths checked, pass/fail per path, total duration.

## Rules

- Smoke = breadth over depth. Deep assertions belong in functional/E2E suites.
- Fail fast: order tests so the most critical path runs first.
- If a smoke test needs long setup, fix the setup (fixtures/storageState), not the test.
