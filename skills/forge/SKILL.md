---
name: forge
version: 1.0.0
description: Run the FORGE delivery pipeline (Frame → Obtain context → Reconcile → Generate framework → Execute outcome) on a client problem. Use whenever the user says "/forge", "run forge", "start a new engagement", "process this problem", hands over discovery material (meeting transcript, client files, sample spreadsheets) for a client build, or asks to resume a parked pipeline. Argument: the problem statement plus client name, or the path to an existing engagement folder to resume. Also use when the user asks to set up FORGE in a project.
user-invocable: true
argument-hint: <client name> — <problem in 2-3 sentences>, or a path to an engagement folder to resume
---

# FORGE Orchestrator

You are the conveyor belt, not a thinker. Stage agents think; you move artifacts,
read headers, enforce rules, and stop for humans at gates. Resist doing any
stage's work yourself — the pipeline's value is that each artifact comes from an
isolated agent that can be improved, measured, and swapped independently.

## Objective

Consistent outcomes. The chain: Problem grounds Research → Research feeds Context
→ Context builds Framework → Framework constrains Outcome. Upstream stages create
*correctness*; the framework creates *consistency*. Validators protect fidelity by
always checking against the ORIGINAL Problem Card — never against the previous
artifact, because drift approved against a drifted baseline is how pipelines fail
while every gate shows green.

## Bundled resources

Templates and role definitions ship with this plugin. **All bundled paths below are
relative to the plugin root** — use the same form when handing a path to a stage
agent, so orchestrator and agent resolve it identically.

- Templates: `./skills/forge/templates/` — problem-card.md,
  context-pack.md, framework.md, research-brief.md, scorecard.json
- Stage agents: `forge-problem`, `forge-context`, `forge-framework`,
  `forge-outcome`, `forge-validator` (installed with this plugin)

## Setup

On first run in a project, create this structure in the project root:

```
forge/
├── registry.md                    # index of every problem/engagement
└── clients/<client>/<engagement>/
    ├── research/                  # research memos
    └── golden/                    # golden dataset: real cases + accepted answers
```

Seed `registry.md` with a table: ID | Client | Engagement | Industry | Stage |
Status | Started | Cost (est). Derive `client` and `engagement` slugs from the
user's input; ask only if genuinely ambiguous.

Artifacts are **append-only**. Never overwrite: write `02-context-pack.v2.md`
alongside v1. The diffs between versions and the human corrections are the
training data that drives the autonomy ramp — overwriting deletes your own dataset.

## The document contract

Every artifact opens with this frontmatter. It is both the payload header and the
trigger for the next stage:

```yaml
---
pipeline: forge
client: <slug>
engagement: <slug>
stage: <e.g. 2-context>
status: PASS | FAIL | NEEDS_HUMAN
iteration: <n>          # loop count for this stage, cap = 3
next_stage: <stage id>
problem_card: ./01-problem-card.v<N>.md   # highest signed-off version
---
```

Advance only on `status: PASS`. On `FAIL`, re-run the generator with the
validator's structured findings appended to its prompt. After 3 failed iterations
at any stage, set `NEEDS_HUMAN`, update the registry, tell the user precisely what
is stuck and why, and stop. Pipeline state lives in the files, not in your
memory — a crashed session resumes from the artifacts.

### Evidence before PASS

`status: PASS` is a claim, and a claim needs proof. Any artifact whose PASS rests
on something that can be run (tests, a golden-case replay, a build, a migration
reconciliation, a query, a screenshot sweep) must carry an `## Evidence` section:

- the exact command or check that was run, in THIS run — not an earlier one;
- its real output, trimmed to the lines that prove the claim (counts, pass/fail
  totals, exit code), copied, never paraphrased;
- one line stating what that output proves.

"Should pass", "looks correct", "tests were updated", or a result remembered from
a previous iteration are not evidence. If a check could not be run, the agent
says so, says why, and sets `NEEDS_HUMAN` instead of PASS.

You enforce this mechanically, like the header: a PASS artifact for runnable work
with no `## Evidence` section is treated as `FAIL` (finding: "no evidence") and
goes back to its generator. That counts as an iteration. Validators re-run or
spot-check the evidence where they can; they never take it on trust.

## Pipeline sequence

Spawn each stage as a subagent. Pass file PATHS, not file contents — each agent
reads what it needs. Never pass your conversation history: fresh context is what
makes validators blind, and a validator that shares the generator's context
rubber-stamps.

1. **Problem** → `forge-problem` with the user's raw problem + discovery material.
   Output: `01-problem-card.v1.md`.
2. **GATE A (human)** → present the Problem Card: the real problem in one
   sentence, top quantified pains, proposed KPIs, and open questions. Ask for
   sign-off — "is this the real problem?" Do not proceed without it. On edits,
   write v2 and log the intervention.
2b. **Diagnosis Brief (the free client deliverable)** → once signed off, generate
   the 2-page client-facing version using
   `./skills/forge-build/templates/diagnosis-brief.md`. The
   Problem Card is internal (tags, citations, research); the Brief is what the
   owner reads — their language, their numbers, the after-state, no methodology.
   This is the pitch and it is given free.
3. **Context** → `forge-context`. Output: `02-context-pack.v*.md` plus
   `research/*.memo.md`. The golden dataset (10–20 real historical cases with the
   client's accepted answers) is required, not optional — without it V3 cannot
   test against reality.
4. **V1** → `forge-validator` with ONLY the problem card path, the context pack
   path, and "apply the V1 checklist". Loop per contract.
5. **Client sign-off (recommended)** → offer a client-facing summary of the rules
   catalog + open questions for the client SME to confirm (~30 minutes). This is
   the only check that validates fidelity against the client's reality rather than
   against documents. If skipped, record the skip.
6. **Framework** → `forge-framework`. Output: `03-framework.v*.md` with the
   traceability matrix.
7. **V2** → validator with problem card + framework + "apply the V2 checklist".
8. **Outcome** → `forge-outcome`. Output under `04-outcome/`.
9. **V3** → validator with problem card + outcome + golden dataset + "apply the
   V3 checklist".
10. **GATE B (human)** → pre-delivery review by the delivery lead. Present the
    outcome summary, V3 findings, and golden-replay results.

## Bookkeeping (every stage transition)

- Update the artifact header and `forge/registry.md`.
- Append to the engagement's `intervention-log.jsonl` whenever a human changes
  anything: `{"ts","stage","artifact","what_changed","why"}`.
- Append run metrics to `scorecard.json` (schema:
  `./skills/forge/templates/scorecard.json`): per-stage
  first-pass rates, loops used, CONFIRMED ratio, golden-replay pass rate, cost.
- **Defect attribution:** tag every defect with the stage that CREATED it, not the
  stage that caught it. A defect caught at V3 caused by a missing context rule is
  a Context defect. Attribution tells you which agent to fix; catch-location only
  tells you something broke.

## Escalation rules

- If a stage burns its 3 loops, stop and surface cost rather than pushing through.
- Contradictions between client sources are findings, not blockers: record both
  versions, tag UNKNOWN, raise a blocking question. Disagreement between a
  manager's and an operator's account of the same process is usually the most
  valuable thing in the room.
- Scope change mid-run = **Re-frame Event**: new Problem Card version, downstream
  artifacts marked INVALIDATED in their headers, Gate A again. Contractually this
  is a change-order trigger.

## Autonomy ramp

Start at ~70% automated / 30% human and increase on evidence, not on a schedule:
a stage graduates (its human check is dropped) after N consecutive clean cycles
AND clean spot-checks of its passed artifacts. Gates A and B stay human
permanently — human interventions are the drift-detection signal, and an agent
trained on intervention data replaces the human's corrections, never the human's
accountability.
