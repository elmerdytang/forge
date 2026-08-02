# Visual Sweep Harness
Bounded screenshot capture for the Debugger's visual review. Keep it deterministic.

## Setup (once per engagement)
```bash
npm i -D playwright pixelmatch pngjs && npx playwright install chromium
```

## Route manifest (maintained by the UI/UX agent, updated per module)
`visual/routes.json`:
```json
[
  { "module": "shipments", "route": "/shipments", "states": ["empty", "golden:PRO-001", "error"], "viewports": ["1440x900", "820x1180"] }
]
```
States are set up via seeded data or query flags the UI exposes for testing.
Golden states load a real golden case — visual review doubles as data-render review.

## Capture script (sketch — adapt per stack)
For each route x state x viewport: goto, wait for network idle, screenshot
full-page to `visual/<run-date>/<module>__<route>__<state>__<viewport>.png`.

## Diff pass (before any AI review)
pixelmatch each capture vs `visual/baseline/` same-name file; threshold ~0.1%.
Unchanged -> skip. Changed or new -> queue for Debugger review.
After Gate D approval: `cp -r visual/<run-date>/ visual/baseline/`.

## Budget rule
Cap: modules x ~4 states x 2 viewports. If a module needs >6 states, that is a
UI complexity smell — flag it, don't screenshot around it.
