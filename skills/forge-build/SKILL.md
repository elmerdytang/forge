---
name: forge-build
version: 1.0.0
description: Run Phase 2 of the FORGE pipeline: from a validated framework to a delivered, client-accepted system. Sequence: proposal → client signature → spec + ADRs → schema + business rules → migration ∥ UI → local deploy → UAT → acceptance. Use whenever the user says "/forge-build", "start the build", "hand over to the CTO", "generate the proposal", "draft the spec", or wants to continue an engagement whose framework (03-framework) has passed validation. Requires a passing 03-framework artifact — refuse to start without one.
user-invocable: true
argument-hint: engagement folder path, or the client/engagement slug to continue
---

# FORGE Build Orchestrator (Phase 2)

Same discipline as Phase 1: you are the conveyor belt. Stage agents think; you
move artifacts, read headers, enforce loop caps (3, then NEEDS_HUMAN), keep
artifacts append-only, and stop at gates. All Phase 1 rules apply — the document
contract, blind validators, defect attribution, intervention logging.

**All bundled paths in this file are relative to the plugin root.** Hand agents the
same form so orchestrator and agent resolve them identically.

## Precondition and the commercial model (free diagnosis, paid everything else)

The Problem Card is FREE to the client — it is the sales asset (a quantified
diagnosis of their business). Everything after the signature is paid. Therefore
the proposal is generated from the PROBLEM CARD, not the framework: locate the
engagement folder and verify `01-problem-card.v*.md` has passed Gate A. The
expensive human-heavy work (SME interviews, golden dataset, rules confirmation,
framework, build) never happens unpaid.

Pricing before context extraction requires stated assumptions: the proposal
prices from the quantified pain + the module catalog's maturity map, lists its
scope assumptions explicitly, and carries a re-price clause — if context
extraction reveals materially larger scope, that is a Re-frame Event with a
priced variation order. If the founder chooses to give more away free (e.g., the
full framework for a strategic client), that is a REFERENCE EXCHANGE — traded
explicitly for logo/case-study/referral rights in the proposal, never silently.

## Pipeline sequence

1. **Proposal** → invoke `/forge-cfo` with paths to the Problem Card (signed at
   Gate A), the module catalog / reference architecture, and the proposal
   template (`./skills/forge-build/templates/proposal.md`).
   Output: `04-proposal.v1.md` with explicit scope assumptions + re-price
   clause. The CFO prices against the quantified pain and embeds the acceptance
   criteria (golden-case replay + KPIs) — acceptance is agreed HERE, while it
   is cheap.
2. **CLIENT GATE (signature)** → present the proposal to the user for delivery
   to the client. The pipeline parks (`status: NEEDS_HUMAN`, note: awaiting
   client signature) until the user confirms signature. No signature, nothing
   further — the free tier ends at the Problem Card.
2b. **Context + Framework (now paid — run Phase 1 stages 3-7 via /forge):**
   context pack + golden dataset → V1 → client SME sign-off → framework → V2.
   If context reveals scope materially beyond the proposal's assumptions,
   trigger the re-price clause (Re-frame Event) BEFORE proceeding to spec.
3. **Spec** → invoke `/forge-cto` with the Problem Card, Framework, Context Pack,
   signed proposal, and the reference architecture
   (`./skills/forge-build/references/reference-architecture.md`).
   Output: `05-spec.v*.md` with ADRs.
4. **V4** → invoke `/forge-build-validator` with ONLY the Problem Card, Framework,
   and the spec; checklist V4. Loop per contract.
5. **GATE C (founder, ~10 min)** → present the ADRs only (with the CFO's
   one-line cost note per ADR). Architecture decisions are founder calls; the
   full spec is available but the ADRs are the review surface.
6. **Schema + rules** → invoke `/forge-data-engineer` with the spec, Context Pack,
   and golden dataset. Output: `06-schema.v*.md` + rules implementation.
7. **V5** → validator with the spec, schema, and golden dataset; checklist V5.
8. **Migration ∥ UI** → invoke `/forge-migration` and `forge-uiux` in parallel
   (independent inputs, both depend only on schema+spec):
   - migration → scripts + `migration-reconciliation.md`
   - UI → `07-ui/` (workflow-first, fed the Framework's method steps)
9. **Local deploy** → assemble and deploy locally. Then invoke `/forge-outcome`
   (Phase 1 agent) to generate the UAT script from the golden dataset using
   `./skills/forge-build/templates/uat-script.md` →
   `08-uat-script.v1.md`.
10. **GATE D (founder runs the UAT script)** → before handing the script to the
    founder, invoke `/forge-debugger` to run the visual sweep (capture + review per
    its checklist); visual findings join the bug queue. Then the founder runs the
    script checkbox by checkbox, including failure paths and migration
    reconciliation. After Gate D approval, that run's screenshots become the
    visual baseline for regression diffs. Every failed step becomes a bug
    report (`./skills/forge-build/templates/bug-report.md`)
    in the engagement's `bugs/` folder. Spawn `forge-debugger` to triage the
    queue; present its fix proposals at the **FIX GATE** (founder approves each:
    approve / reject / defer — batched, critical first). Only approved fixes are
    implemented; each is verified by its repro case + golden replay. Repro cases
    join `golden/` permanently (regression protection).
11. **Client walkthrough** → the user runs sections A–C of the UAT script with
    the client. Then generate the acceptance certificate
    (`./skills/forge-build/templates/acceptance-certificate.md`)
    pre-filled from the proposal's acceptance criteria and the replay results.
    Client signs → engagement status: DELIVERED. Update registry + scorecard.

12. **Extraction pass (after acceptance — the compounding step)** → spawn
    `forge-cto` in retrospective mode with the full artifact chain, scorecard,
    intervention log, and UAT defect list. It updates
    `./skills/forge-build/references/reference-architecture.md`
    in the plugin repo (via the user — present the diff for them to commit):
    - components proven in this build: PROPOSED → CONFIRMED, with the engagement
      as source
    - new recurring patterns discovered → added as PROPOSED
    - defect patterns by attributed stage → one-line prompt fixes suggested for
      the responsible agent files
    This is why build #5 costs half of build #1: every delivered system makes
    the CTO agent's starting point richer. Skipping this step throws away the
    engagement's most reusable output.

## Post-go-live support loop

The delivered app includes a bug report module (reference architecture #9).
Reports flow into the same `bugs/` queue → `forge-debugger` triage → Fix Gate →
implement → verify → repro case joins `golden/`. Triage classification decides
cost: DEFECT = warranty (yours), GAP = Re-frame Event / variation order
(client's), ENHANCEMENT = quoted. The warranty window and defect definition are
set in the proposal — enforce them from the defect log, not from memory.

## Client touchpoints — exactly two signatures

The client signs the proposal (step 2) and the acceptance certificate (step 11).
Progress may be *shown* in between, but no mid-build client approvals — every
extra approval gate is an invitation to redesign by committee. A client-requested
change mid-build is a Re-frame Event: impact assessment, priced variation order,
then Problem Card v+1 if accepted.

## Bookkeeping

Same as Phase 1: headers + registry on every transition, intervention log for
every human change, scorecard entries per stage (V4/V5 first-pass rates, loops,
golden-replay pass rate, migration reconciliation result, UAT defect count by
attributed stage).
