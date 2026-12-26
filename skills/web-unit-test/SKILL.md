---
name: web-unit-test
description: Generate and run unit tests for a website/platform codebase (components, functions, hooks, utilities) without the user writing them. Use when user asks for تست واحد / یونیت تست for their coded website.
---

# Web Unit Test

Generate unit tests for the project the user points to (or the current workspace project).

## Workflow

1. Inspect the project first: `package.json` / `pyproject.toml`, existing test config (Vitest, Jest, Pytest), test folders, and source layout. Reuse the existing stack; only add a framework if none exists.
2. Identify testable units: pure functions, utilities, hooks, and components. Skip trivial presentational files.
3. Write tests in the project's conventional test location, following existing naming/style (e.g. `*.test.ts`, `tests/`).
4. Mock only external boundaries (network, timers, storage, APIs). Assert behavior/output, not implementation details.
5. Cover: normal cases, edge cases, empty/null inputs, and error paths for each unit.
6. Run only the new/relevant test files first, then the unit suite. Fix test-code errors yourself; do not change app code unless the user asked.
7. Report: files created, command run, pass/fail counts, and any uncovered risky units.

## Rules

- Prefer Vitest/Jest + Testing Library for JS/TS; Pytest for Python.
- Keep tests fast and deterministic: no real network, no sleeps.
- Aim for meaningful coverage of changed/critical code, not 100% boilerplate.
