---
name: web-functional-test
description: Generate and run functional tests verifying website features against requirements/user stories. Use when user asks for تست عملکردی / فانکشنال.
---

# Web Functional Test

Verify each feature does what its specification says, from the user's view.

## Workflow

1. Collect requirements from: user message, README/spec docs, or the site's visible features if no spec exists. State which source you used.
2. Turn each requirement into at least one scenario: precondition → action → expected observable result.
3. Implement scenarios in the project's stack (Playwright for browser flows, framework tests for logic).
4. Run them against the running/test environment; record pass/fail per requirement.
5. For failures, capture evidence (screenshot, response body, console log) andexpected-vs-actual.
6. Report a requirement matrix: requirement, scenario, result.

## Rules

- One scenario per requirement minimum; label tests with the requirement name.
- Expected results come from the spec, not from current behavior.
- Flag unspecified behavior as a question/finding, not a silent pass.
