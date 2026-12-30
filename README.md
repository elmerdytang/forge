# FORGE

A document-driven, multi-agent delivery pipeline for Claude Code.

Give it a client problem and discovery material; it produces a validated Problem
Card, a Rules & Context Pack, a custom framework, and a delivered outcome — with
blind validators between every stage, two human gates, and per-stage metrics.

**F**rame the problem → **O**btain context → **R**econcile (validate) →
**G**enerate framework → **E**xecute outcome

## Install

```
/plugin marketplace add elmerdytang/forge
/plugin install forge@forge
```

Installed plugins are available in every project on the machine.

## Use

In any project:

```
/forge Acme Manufacturing — cost estimation takes 3 hours per quote in Excel
```

Then drop your discovery material (transcripts, sample spreadsheets, SOPs) in
when asked. The pipeline creates `forge/clients/<client>/<engagement>/` in the
project and writes every artifact there.

You appear three times: **Gate A** (sign off that it's the real problem),
**context questions** (if blocking unknowns surface), and **Gate B**
(pre-delivery review). Everything else — research, context extraction,
validation loops, framework generation, build — runs without you.

## Phase 2: /forge-build

Once a framework passes validation, `/forge-build` takes the engagement to a
delivered system:

```
04-proposal (CFO prices vs quantified pain, acceptance criteria embedded)
  -> CLIENT SIGNATURE  (no signature, no spec -- the commercial firewall)
  -> 05-spec + ADRs (CTO agent, starts from the reference architecture)
  -> V4 -> GATE C (founder reviews ADRs only, ~10 min)
  -> 06-schema + business rules (Data & Logic Engineer)
  -> V5 -> 06c-build-plan (small tasks tied to spec sections, test first)
  -> migration + UI in parallel, working the plan -> local deploy
  -> 08-UAT script (generated from golden cases) -> GATE D (founder)
  -> client walkthrough -> acceptance certificate -> DELIVERED
```

The client signs exactly twice: proposal and acceptance. Acceptance criteria are
pre-agreed in the proposal (golden-case replay + KPIs), so final approval is a
checklist, not a negotiation.

## What's inside

| Component | Role |
|---|---|
| `skills/forge` | Orchestrator. The process: sequencing, gates, loop caps, bookkeeping |
| `agents/forge-problem` | Stage 1 — root-cause analysis + outside-in research → Problem Card |
| `agents/forge-context` | Stage 2 — rules catalog, data dictionary, golden dataset |
| `agents/forge-framework` | Stage 4 — industry-acronym framework + traceability matrix |
| `agents/forge-outcome` | Stage 6 — builds the deliverable, self-replays golden cases |
| `agents/forge-validator` | V1/V2/V3 — blind validation against the original Problem Card |
| `skills/forge-build` | Phase 2 orchestrator: proposal → spec → schema → UI → UAT → acceptance |
| `agents/forge-cfo` | Prices proposals against quantified pain; costs ADRs; gate advisor |
| `agents/forge-cto` | Spec + ADRs from framework + reference architecture |
| `agents/forge-ubp-payments` | CTO's UnionBank payments specialist: spec + build of collection, disbursement and reconciliation; carries field notes from the Ice Lang QR Ph build |
| `agents/forge-data-engineer` | Schema AND business-rules implementation |
| `agents/forge-migration` | Legacy data ingest + reconciliation report |
| `agents/forge-uiux` | Mockup per menu item during the spec, then workflow-first UI from framework method steps |
| `agents/forge-build-validator` | V4/V5 — blind validation for the build phase |
| `skills/forge-cmo`, `skills/forge-cmo-local` | Marketing orchestrators (general, and location-based businesses) |
| `skills/forge-marketing`, `skills/forge-marketing-validator` | 9-step campaign playbook and its blind gates M1–M3 |
| `skills/forge-cmo-crew`, `skills/forge-crew-*` | Prospecting, content, ads, community and retention crew |
| `skills/forge-contract` | Module contracts: owners, data shapes, seams |

### Using one role on its own

All 13 roles also work outside a FORGE run. Each file has a standalone mode that
says what to use it for, what it needs, what it gives back, where it stops and who
it hands off to. For example: "Use forge-debugger on this broken report" or "Use
forge-cfo to check this price". Working roles load one business's facts per job.
The two validators load none, so their check stays blind.

## Design rules

- **Artifacts are append-only.** Versions, never overwrites — the diffs are training data.
- **Validators are blind.** They see the Problem Card and the artifact, nothing else.
- **Always validate against the original Problem Card**, never the previous artifact.
- **Loop cap: 3**, then escalate to a human.
- **Every claim is tagged** CONFIRMED / INFERRED / UNKNOWN with a source citation.
- **Behavioral evidence beats testimony** — a rule from an interview alone stays INFERRED until an artifact confirms it.
- **Golden dataset required** — real historical cases with accepted answers; the outcome is tested by replaying them.
- **Defect attribution** — tag defects with the stage that created them, not the one that caught them.
- **Evidence before PASS** — a PASS on runnable work carries the command and its real output from this run, or it is a FAIL.
- **Test first, from the golden cases** — build agents write the failing test before the code; expected values come from the golden dataset, never from the code.
- **The build follows a plan** — `06c-build-plan` breaks the build into small tasks tied to spec sections; deviations stop for a human, they are never decided in the build.

The last three rules adapt ideas from [Superpowers](https://github.com/obra/superpowers)
by Jesse Vincent (MIT License): verification before completion, test-driven
development, plan writing, per-task agents and systematic debugging, rewritten
to fit FORGE's gates and document contract.

## Model routing

Each agent sets its own model in frontmatter (`model: sonnet` / `opus` / `haiku`).
Edit `agents/*.md` to change routing. Before client work, decide which models may
see raw client data and set the policy in your own fork.

## Other platforms

The `qoder` branch holds a Qoder-native port (plugin format `.qoder-plugin`) —
same artifacts and templates, different frontmatter. Run a cross-platform
consistency check before using it on client work. The IP is the role prompts, templates, and document contract; the
platform is a disposable executor.

## Fork it

Everything is plain markdown. The role prompts, templates, and checklists are the
IP; the platform is a disposable executor. To adapt: edit `agents/*.md` and
`skills/forge/templates/*`. To port to another LLM: keep the files, write a new
adapter.

## License

MIT
