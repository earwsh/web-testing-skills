---
name: web-sanity-test
description: Run focused sanity tests on recently changed/fixed website areas after a fix or deploy. Use when user asks for تست سلامت / sanity test.
---

# Web Sanity Test

A focused check that a specific change works and didn't obviously break its neighborhood.

## Workflow

1. Identify the change scope from the user's message or `git diff`/recent commits.
2. Select sanity cases: the changed flow itself (happy path), plus the nearest adjacent flows sharing the component/API.
3. Write/run these as targeted Playwright (or framework) tests in the project stack; reuse existing tests for the area when present instead of duplicating.
4. Verify both: the fix works (including its original failing scenario) and adjacent flows still pass.
5. Keep it narrow and fast — sanity is not a full regression run.
6. Report: change tested, cases run, pass/fail, and any adjacent breakage.

## Rules

- Always include a reproduction of the original issue as the first case.
- Scope strictly to the change; note out-of-scope risks separately instead of expanding the run.
- If adjacent flow fails, stop and report — do not silently widen into a regression project.
