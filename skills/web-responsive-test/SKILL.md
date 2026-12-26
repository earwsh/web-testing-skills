---
name: web-responsive-test
description: Test website layout and usability at mobile, tablet, and desktop viewport sizes. Use when user asks for تست واکنش‌گرا / ریسپانسیو.
---

# Web Responsive Test

Verify the site adapts correctly across screen sizes.

## Workflow

1. Define viewports: mobile (390×844), tablet (768×1024), desktop (1440×900) — adjust to the project's breakpoints if defined in CSS/config.
2. Run key pages/journeys in Playwright with each viewport (device emulation for mobile).
3. At each size assert: no horizontal overflow, navigation collapses/expands correctly, tap targets usable, text readable without zoom, images not distorted.
4. Screenshot every page × viewport as evidence.
5. Report per page/viewport: layout problems found (overflow, overlap, hidden elements, tiny targets) with screenshots.

## Rules

- Touch/mobile emulation matters: use device descriptors, not just resized windows.
- Flag content hidden at any size if it is reachable on others.
- Keep assertions about layout/visibility, not exact pixel perfection.
