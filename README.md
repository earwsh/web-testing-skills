# web-testing-skills

14 agent skills for testing websites and platforms — each skill teaches the agent to generate and run one type of test, so you don't have to write tests yourself.

## Skills

| Skill | Test type |
|---|---|
| `web-unit-test` | Unit test — components, functions, hooks |
| `web-integration-test` | Integration — frontend ↔ backend ↔ database |
| `web-black-box-test` | Black box — specification-only testing |
| `web-dynamic-test` | Dynamic — runtime behavior in a real browser |
| `web-functional-test` | Functional — features vs. requirements |
| `web-negative-test` | Negative — invalid input, unauthorized access |
| `web-automated-test` | Automated — Playwright suite ready for CI |
| `web-ui-test` | UI — screens, elements, states |
| `web-e2e-test` | E2E — full user journeys |
| `web-cross-browser-test` | Cross-browser — Chromium / Firefox / WebKit |
| `web-responsive-test` | Responsive — mobile / tablet / desktop |
| `web-smoke-test` | Smoke — critical paths as a deploy gate |
| `web-sanity-test` | Sanity — focused check after a fix |
| `web-regression-test` | Regression — existing behavior stays intact |

## Install

With the [skills CLI](https://skills.sh):

```bash
npx skills add https://github.com/earwsh/web-testing-skills --skill web-e2e-test
```

(replace `web-e2e-test` with any skill above.)

Or manually copy a skill folder into your project's `.opencode/skills/` (OpenCode) or `~/.config/opencode/skills/` (global).

## Usage

Just ask your agent in natural language, e.g.:

- «تست اسموک بگیر» → loads `web-smoke-test`
- "run end-to-end tests for the checkout flow" → loads `web-e2e-test`
- «تست واحد بنویس» → loads `web-unit-test`

Each skill inspects your project stack first (Playwright, Vitest/Jest, Pytest, …), writes the tests in your project's conventions, runs them, and reports pass/fail with evidence.
