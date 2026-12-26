---
name: web-black-box-test
description: Design and run black-box tests for a website from user/spec perspective only, without reading implementation code. Use when user asks for تست جعبه سیاه.
---

# Web Black Box Test

Test the website purely by its observable behavior and specification.

## Workflow

1. Do not inspect source code. Gather spec from: the live/local site itself, README/docs, or the user's described features.
2. List user-visible features and inputs (forms, filters, buttons, pages).
3. Design cases per feature:
   - Equivalence partitioning: valid and invalid input classes.
   - Boundary values: min/max length, dates, quantities, pagination edges.
   - Decision rules: only where combinations matter (e.g. discount codes).
4. Execute cases against the running site (Playwright or browser), recording input, expected result, actual result.
5. Report a case table: pass/fail per case, with screenshots or response evidence for failures.

## Rules

- Expected results come from the spec/site behavior, never from code.
- Cover every visible input with at least one valid and one invalid case.
- Note ambiguities in the spec as findings instead of guessing.
