---
name: web-dynamic-test
description: Run dynamic/runtime tests of a website in a real browser (rendered DOM, console errors, network). Use when user asks for تست داینامیک.
---

# Web Dynamic Test

Verify the running website's actual runtime behavior in a browser.

## Workflow

1. Start or locate the running site (dev server command from `package.json`/README, or a URL the user gives). Use headless Chromium via Playwright unless told otherwise.
2. Wait for `networkidle` before inspecting dynamic pages.
3. Visit each key page/route; capture: rendered DOM, screenshot, console errors/warnings, failed network requests.
4. Exercise main interactions (clicks, form fills, navigation) and re-check console/network after each.
5. Check for: JS errors, broken assets (404s), unhandled failed requests, stuck loaders, layout overflow.
6. Report per page: status, console errors, failed requests, and evidence (screenshots) for problems.

## Rules

- Never judge a dynamic page before `networkidle`.
- Prefer role/text locators over brittle CSS.
- Close the browser and stop any server you started when done.
