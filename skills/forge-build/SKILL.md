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
   Output: `05-spec.v*.md` with ADRs. If the engagement moves or reads money
   through UnionBank, the CTO spawns `forge-ubp-payments` (SPEC mode) for the
   payments section. Its `05-spec-payments.v*.md` sits in the engagement folder
   and its ADRs join the Gate C review.
4. **V4** → invoke `/forge-build-validator` with ONLY the Problem Card, Framework,
   and the spec; checklist V4. Loop per contract.
5. **GATE C (founder, ~10 min)** → present the ADRs only (with the CFO's
   one-line cost note per ADR). Architecture decisions are founder calls; the
   full spec is available but the ADRs are the review surface.
6. **Schema + rules** → invoke `/forge-data-engineer` with the spec, Context Pack,
   and golden dataset. Output: `06-schema.v*.md` + rules implementation.
7. **V5** → validator with the spec, schema, and golden dataset; checklist V5.
7a. **Build plan (no new gate)** → invoke `/forge-cto` in PLAN mode with the spec,
   `06-schema.v*.md`, and the golden dataset. Output: `06c-build-plan.v*.md` from
   `./skills/forge-build/templates/build-plan.md`. It turns
   steps 7b and 8 into a list of small tasks, each one sitting of work, each
   naming: the stage that owns it (payments / migration / UI), the exact files it
   creates or changes, the spec section and rule IDs it serves, the golden cases
   that prove it, the test to write first, and the command plus expected output
   that shows it is done. No placeholders ("TBD", "handle edge cases", "similar to
   task 3"). The plan decides nothing new: anything the spec or schema leaves open
   is a blocking question (`NEEDS_HUMAN`), not a choice made in the plan. Before
   it advances, check the plan's coverage table: every spec module and every rule
   ID maps to at least one task. A gap is a `FAIL` back to the CTO. The founder
   does not approve the plan. It is derived from artifacts already approved at
   Gate C and V5.
7b. **Payments (only if the spec has a module owned by `forge-ubp-payments`)** →
   invoke `/forge-ubp-payments` in BUILD mode with the spec, `06-schema.v*.md`, and
   the golden dataset. Output: the payments module + `06b-payments.v*.md` (test
   matrix results, deviations). It runs in parallel with step 8 (same inputs:
   schema + spec). Its sandbox test cases join `golden/`. Schema deviations it
   raises go back to `forge-data-engineer` → V5 again. Never patch them
   silently. No UAT or production (real-money) call runs without the founder's
   explicit approval for that run.
8. **Migration ∥ UI** → invoke `/forge-migration` and `forge-uiux` in parallel
   (independent inputs, both depend only on schema+spec):
   - migration → scripts + `migration-reconciliation.md`
   - UI → `07-ui/` (workflow-first, fed the Framework's method steps)

   **Working the plan (applies to 7b and 8).** Hand each build agent the path to
   `06c-build-plan.v*.md`. It works its own tasks in order, test first, and
   appends one line per finished task to `06c-progress.md` (task id, files
   touched, the command run, the result). That ledger is append-only and is how
   a crashed or compacted session resumes: read it, skip what is done, continue.

   - **Default: one agent per stage** works all of its tasks. Cheapest.
   - **Per-task agents** when a stage has more than about 12 tasks, or its later
     tasks would otherwise run on a tired context: spawn one fresh agent per
     task with the stage agent's role, the single task brief, and paths only.
     After each task, spawn a fresh checker with ONLY that task brief, the spec
     sections it cites, and the diff. The checker answers two things: does the
     change do what the spec section says, and does the task's evidence prove
     it. A fail goes back to the task's agent, loop cap 3. Record which mode was
     used in the scorecard, with task count and loops.
   - **Deviations stop the line.** If a task cannot be done as the spec, schema
     or golden dataset says, the agent does not pick an answer and move on. It
     records the conflict, sets `NEEDS_HUMAN`, and the other tasks that do not
     depend on it continue. No ruling is ever made inside the ledger.
   - A task is done only with evidence, per the document contract.
9. **Local deploy** → assemble and deploy locally. Then invoke `/forge-outcome`
   (Phase 1 agent) to generate the UAT script from the golden dataset using
   `./skills/forge-build/templates/uat-script.md` →
   `08-uat-script.v1.md`. If a payments module exists, the script must include
   its failure paths (insufficient funds, TF, timeout → status check, duplicate
   senderRefId, recon mismatch).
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

12. **GO-LIVE (acceptance is not production)** → generate the go-live plan
    (`./skills/forge-build/templates/golive-plan.md`) and the
    turnover record (`.../turnover.md`). Non-negotiable before cutover:
    **accounts and secrets transferred to the CLIENT** (a system running on the
    builder's accounts is a dependency neither side wants — learned the hard
    way), security + data-privacy review passed, migration rehearsed with a
    matching reconciliation, rollback plan written, staff trained. If a payments
    module exists, attach `forge-ubp-payments`'s environment promotion checklist:
    UBP UAT and production credentials issued in the client's name and held in
    the client's secret store, and a minimum-amount live test approved by the
    founder. Then cutover in a low-volume window; legacy goes read-only, never
    deleted.
13. **HYPERCARE** (window defined in the proposal) → daily Debugger triage on
    the bug queue; exit only on the stated criteria AND a KPI baseline captured
    against the Problem Card targets. If a payments module exists, its daily
    reconciliation must run clean (or have every exception owned and closed)
    before exit. That measurement is the case study — and the evidence for the
    next client in the vertical.
14. **Extraction pass (after hypercare exit — the compounding step)** → spawn
    `forge-cto` in retrospective mode with the full artifact chain, scorecard,
    intervention log, and UAT defect list. It updates
    `./skills/forge-build/references/reference-architecture.md`
    in the plugin repo (via the user — present the diff for them to commit):
    - components proven in this build: PROPOSED → CONFIRMED, with the engagement
      as source
    - new recurring patterns discovered → added as PROPOSED
    - defect patterns by attributed stage → one-line prompt fixes suggested for
      the responsible agent files (including `forge-ubp-payments`'s Knowledge
      Pack when UBP facts proved stale)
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
attributed stage, and for payments builds: P-checklist pass and day-1 recon
result; for the build plan: task count, per-stage or per-task mode, loops per
task, PASS artifacts bounced for missing evidence, and deviations raised).
