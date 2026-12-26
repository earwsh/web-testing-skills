---
name: web-regression-test
description: Run and maintain regression tests ensuring website changes don't break existing features. Use when user asks for تست رگرسیون.
---

# Web Regression Test

Prove existing behavior still works after changes.

## Workflow

1. Baseline: run the project's existing test suite (unit + E2E) on the current code and record results before changes, if a comparison is requested.
2. If no suite exists, build the regression core: smoke paths + main journeys + critical feature tests (see web-smoke-test / web-e2e-test skills).
3. After the change (or on demand), run the full regression set; classify failures as: real regression, flaky test, or environment issue — prove the classification with a rerun.
4. Optionally add screenshot/visual comparison for key pages to catch layout regressions.
5. Report: tests run, pass/fail/flaky counts, regressions found with evidence, and which new tests were added to cover the change.

## Rules

- A failing regression test blocks "done" until explained.
- Never delete or weaken a failing test to make the run green; report it.
- Flaky tests get quarantined explicitly (marked, reported), never silently retried into passing.
- New features/fixes must land with a regression test in the suite.
