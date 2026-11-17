# Fluid interface rules (FORGE UI reference)

How a FORGE screen should *feel* under a finger or a mouse. Layout rules (no
overlap, readable contrast, designed empty states) live in forge-uiux and the
visual sweep; this page covers response, motion and touch. Distilled from
Apple's WWDC design talks (chiefly *Designing Fluid Interfaces*, 2018) as
translated for the web by the `apple-design` skill. Where that skill is
installed, load it for the full version; this page is the portable minimum, so
an agent without the skill (Qoder, another account) still has the rules.

Who reads this: **forge-uiux** when building `07-ui/`, **forge-debugger** when
running the visual sweep. The operator is a PH SME staff member, often on a
cheap Android tablet or a touch POS, often in a hurry. Fluid here means *fast
and certain*, not decorative.

## Build rules (forge-uiux)

1. **Feedback on press, not on release.** Every tappable control changes state
   the instant it is pressed (`:active` scale ~0.97 or a fill change, ≤100 ms).
   No ~300 ms tap delay: `touch-action: manipulation` on interactive areas.
2. **Nothing on the input path that isn't essential.** No artificial delays,
   no debounce on buttons, no "wait for the animation" before the next tap is
   accepted. A double-tap on Pay must not double-charge: disable on press and
   make the action idempotent server-side; never rely on animation timing.
3. **Long work shows status immediately.** If a call takes >300 ms (payment,
   dispense, sync), show a pending state on press and resolve it in place.
   Status, completion, warning, error: each has its own look and copy.
4. **Drags track 1:1.** Sheets, drawers, sliders, swipe rows follow the finger
   from where it grabbed (keep the grab offset), with pointer capture. Animate
   only `transform` and `opacity`.
5. **Everything can be interrupted.** A closing sheet that is grabbed again
   follows the finger. Never lock input during a transition. Gesture-driven
   motion uses springs (e.g. Motion: `type: 'spring', bounce: 0`), which start
   from the current on-screen value; CSS transitions only for non-gesture
   state changes.
6. **No bounce by default.** Critically damped springs (no overshoot, response
   ~0.3–0.4 s) everywhere. A little bounce only after a flick or throw.
7. **Flicks go where they were thrown.** On release, project the landing point
   from velocity and snap to the nearest stop to *that*:
   `projected = current + (v/1000) * 0.998 / (1 - 0.998)`. A quick flick down
   dismisses a sheet even if it only moved 40 px.
8. **Same way in, same way out.** A panel that slides in from the right leaves
   to the right. Menus and popovers grow from the control that opened them
   (`transform-origin` at the trigger).
9. **Soft edges.** Dragging past a limit resists progressively (rubber-band);
   it does not stop dead.
10. **Taps are forgiving.** Targets ≥44 px; ~10 px of slop before a press
    becomes a drag; dragging off a button cancels it. Only pay the double-tap
    delay where double-tap really exists.
11. **Undo over confirm.** Easy undo for slips; a confirmation dialog only for
    actions that are destructive and cannot be undone. Overused confirms get
    clicked through.
12. **Respect the device settings.**
    - `prefers-reduced-motion: reduce` → short cross-fades instead of slides,
      springs and parallax. Feedback stays; movement goes.
    - `prefers-reduced-transparency: reduce` → solid surfaces, no blur.
    - `prefers-contrast: more` → solid backgrounds, visible borders.
13. **Translucent chrome, used sparingly.** Sticky bars may use
    `backdrop-filter` with content scrolling under; never stack a light
    translucent layer on another. On low-end devices prefer solid. Measure
    before adding `will-change`.
14. **Type scales with size.** Tighter tracking and leading on large headings
    (`letter-spacing: -0.02em`, `line-height: ~1.1`), body near 0 and ~1.5.
    Sizes and spacing in `rem` so a larger system font doesn't break layout.

## Review checklist (forge-debugger, visual sweep)

Static screenshots cannot see these, so the harness must script them. Each
failure is a bug report (classification usually DEFECT, stage UI) into the Fix
Gate queue, like any visual finding.

| # | Check | How to script it (Playwright) |
|---|---|---|
| F1 | Primary buttons show a pressed state before release | `mouse.down()` on the button, screenshot, `mouse.up()`; pressed frame must differ from idle |
| F2 | No dead time after a tap | time from `click` to first visible change ≤100 ms (trace or `performance.now()` probe) |
| F3 | Long actions show pending on press | throttle the network, tap Pay/Dispense, screenshot at 200 ms: pending state present |
| F4 | Double-tap does not double-submit | `dblclick` on submit; exactly one request/record |
| F5 | Sheets and drawers can be grabbed and dragged back mid-close | start close, `mouse.down` on the sheet mid-way, move up; sheet follows |
| F6 | Exit path matches entry path | screenshot mid-open and mid-close; same edge |
| F7 | Reduced motion honoured | new context with `reducedMotion: 'reduce'`; no slide/spring, a fade only, feedback still visible |
| F8 | Targets big enough | every interactive element's box ≥44×44 px at the small-tablet viewport |
| F9 | Larger text doesn't break layout | set root `font-size: 125%`, re-capture key screens; no overlap or truncation |

Limits, stated in the sweep report: these checks catch *missing* behaviour,
not *how good* the motion feels. Feel stays with the founder at Gate D, on a
real device.
