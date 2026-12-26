---
name: web-integration-test
description: Generate and run integration tests between website parts (frontend-backend, API-database, service wiring). Use when user asks for تست یکپارچگی / اینتگریشن تست.
---

# Web Integration Test

Test how parts of the website work together, using real calls between layers.

## Workflow

1. Inspect the project: backend framework, API routes, database layer, existing test setup (Supertest, Pytest, Playwright APIRequest, Testcontainers).
2. Map the integrations in scope: e.g. UI form → API endpoint → database write/read-back; auth token flow; third-party service stubs.
3. Write tests in the project's conventional test location and stack. Use a test database/environment when available; never touch production data.
4. Assert end-to-end data flow: request sent correctly, correct status/body, state actually persisted or reflected in the UI.
5. Include failure wiring: invalid payload rejected, unauthorized access blocked, downstream error handled.
6. Tear down/roll back test data after each case so reruns stay green.
7. Run the integration suite and report: integrations covered, files created, pass/fail, and data-setup notes.

## Rules

- Prefer real HTTP calls over mocking the layer being tested.
- Stub only external third parties (payment, email, SMS).
- Seed minimal fixtures per test; avoid shared mutable state between tests.
