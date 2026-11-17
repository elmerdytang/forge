---
pipeline: forge
client:
engagement:
stage: 12-golive
status:
iteration: 1
next_stage: 13-hypercare
problem_card:
---
# Go-live plan: [Client] — [Engagement]
*Acceptance is not production. Nothing below is skipped; a "no" in §1 moves the date.*

## 1. Go / no-go checklist (all must be YES before cutover)
| # | Condition | YES/NO | Evidence | Owner |
|---|-----------|--------|----------|-------|
| 1 | Acceptance certificate signed | | | |
| 2 | Accounts and secrets are in the CLIENT's name (turnover record §1–2 complete) | | turnover.md | |
| 3 | Security + data-privacy review passed (spec §7) | | | |
| 4 | Migration rehearsed end to end; reconciliation matches | | migration-reconciliation.md | |
| 5 | Rollback plan written and the restore tested (§4) | | | |
| 6 | Staff trained; each role has done its golden case on the live system (§5) | | | |
| 7 | Backups running and one restore verified | | | |
| 8 | Monitoring and alerts reach a named person | | | |
| 9 | Bug report channel live and tested (in-app module → `bugs/` queue) | | | |
| 10 | Payments only: UBP UAT + production credentials issued to the client and held in the client's secret store; minimum-amount live test approved by the founder | | forge-ubp-payments promotion checklist | |

## 2. Cutover window
- Date and time: [low-volume window; say why this window]
- Freeze on the legacy system from: [time] · Who announces it: [name]
- People on call: [provider] · [client decision-maker] · [client operator]
- Go/no-go call: [time], decided by: [name]

## 3. Cutover runbook
| Step | Action | Owner | Expected result | Done (time) |
|------|--------|-------|-----------------|-------------|
| 1 | Final backup of legacy data | | | |
| 2 | Legacy set to read-only (never deleted) | | | |
| 3 | Final migration run | | | |
| 4 | Reconciliation: legacy totals vs migrated totals | | match, or every difference listed | |
| 5 | Smoke test: [N] golden cases on production | | accepted answers reproduced | |
| 6 | Switch users to the new system | | | |
| 7 | First real transaction watched end to end | | | |

## 4. Rollback
- Trigger (any one): [reconciliation mismatch above ₱X / a golden case fails on
  production / money or data wrong / work blocked more than N minutes]
- Who calls it: [name]. Latest point of no return: [time/step]
- Steps: [exact steps back to the legacy system] · Time needed: [N min]
- Data entered in the new system before rollback: [how it is carried back]

## 5. Training
| Role | People | Golden case they ran | Date | Signed off |
|------|--------|----------------------|------|------------|

## 6. Hypercare (from the proposal)
- Window: [dates] · Daily triage time: [time] · Client contact: [name]
- Response times by severity: critical [ ] · major [ ] · minor [ ]
- Exit criteria: [as stated in the proposal], AND a KPI baseline captured
  against the Problem Card targets, AND (payments) daily reconciliation clean or
  every exception owned and closed.

## 7. KPI baseline (filled at hypercare exit — this is the case study)
| KPI | Before (Problem Card) | Target | Measured | How measured |
|-----|-----------------------|--------|----------|--------------|

## Evidence
(real output of the reconciliation, the production smoke test and the restore test)
