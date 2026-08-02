---
pipeline: forge
client:
engagement:
stage: 8-uat
status:
iteration: 1
next_stage: gate-d
problem_card:
---
# UAT Script: [Client] — [Engagement]
*Run by the founder first (all sections), then with the client (sections A-C).
Check every box. A failed step = defect logged with stage attribution.*

## A. Smoke (10 min)
- [ ] Login per role; each role sees only its views
- [ ] Navigation: every menu reachable, no dead ends
## B. Golden-case replay (core — from golden/)
For each of [N] cases:
- [ ] Case #_: enter/upload as operator would → extraction verified vs source doc
- [ ] Expected outputs match client-accepted answers (printed beside each step)
- [ ] Charges/calculations equal historical accepted values
- [ ] Handover artifact (e.g., to accounting) generated correctly
## C. Edge cases (from Context Pack §4 — one step per edge case)
- [ ] [edge case]: system supports / kills / escalates as specified
## D. Failure paths (founder only)
- [ ] Wrong file type / unreadable scan → correct rejection + message
- [ ] Duplicate entry (same key twice) → blocked or flagged
- [ ] Missing required doc → workflow halts, asks for it
- [ ] Threshold breach → approval requested from correct role
## E. Migration verification
- [ ] Reconciliation report: legacy totals = migrated totals; unmatched records listed & explained
- [ ] Golden cases present and correct post-migration
## Sign-off
Founder (Gate D): ______ Date: ______
