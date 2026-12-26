---
name: web-negative-test
description: Generate and run negative tests for website inputs and flows (invalid data, unauthorized access, error handling). Use when user asks for تست منفی.
---

# Web Negative Test

Prove the website rejects/handles bad input and unauthorized use correctly.

## Workflow

1. Inventory inputs and guarded actions: login/signup forms, search, upload, checkout, admin routes, API params.
2. For each, write negative cases:
   - Empty, malformed, too-long, and out-of-range values.
   - Wrong credentials, expired/absent token, unauthorized role accessing protected pages/APIs.
   - Double submit, missing required fields, unsupported file types.
3. Execute via UI and/or API (whichever layer the guard lives in). Assert: proper rejection, helpful error message, no state corruption (nothing saved, no session created).
4. Check error pages/console for stack traces or leaked internals; report those as findings.
5. Report per case: attack/input, expected rejection, actual result.

## Rules

- A negative test passes only if the system both rejects AND stays consistent.
- Never run destructive cases against production data; use test accounts/data.
- Include at least one auth-bypass attempt per protected area.
