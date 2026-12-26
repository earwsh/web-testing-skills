---
name: web-automated-test
description: Convert manual website test scenarios into a maintainable automated Playwright test suite ready for CI. Use when user asks for تست خودکار / اتوماسیون تست.
---

# Web Automated Test

Turn test scenarios into a durable automated suite with Playwright best practices.

## Workflow

1. Inspect the project: existing Playwright config/tests, base URL, env variables, CI setup. Reuse them; create `playwright.config.ts` only if missing.
2. Structure the suite:
   - `tests/` grouped by feature area.
   - Fixtures/pages objects for repeated flows (login helper, seed data).
   - `storageState` for authenticated sessions instead of logging in per test.
3. Use resilient locators: `getByRole`, `getByLabel`, `getByText` first; avoid brittle CSS/XPath.
4. Make tests isolated (own data/context), parallel-safe, with sensible retries only in CI config.
5. Add trace/screenshot/video capture on failure in config.
6. Run the suite locally; fix flakiness (waits via auto-waiting assertions, not sleeps).
7. Report: structure created, test count, run result, and the command/CI hook to use.

## Rules

- No `waitForTimeout`/sleeps; use web-first assertions.
- Secrets via env vars, never hardcoded.
- Each test must be runnable alone and in parallel.
