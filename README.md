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

## What's inside

| Component | Role |
|---|---|
| `skills/forge` | Orchestrator. The process: sequencing, gates, loop caps, bookkeeping |
| `agents/forge-problem` | Stage 1 — root-cause analysis + outside-in research → Problem Card |
| `agents/forge-context` | Stage 2 — rules catalog, data dictionary, golden dataset |
| `agents/forge-framework` | Stage 4 — industry-acronym framework + traceability matrix |
| `agents/forge-outcome` | Stage 6 — builds the deliverable, self-replays golden cases |
| `agents/forge-validator` | V1/V2/V3 — blind validation against the original Problem Card |

## Design rules

- **Artifacts are append-only.** Versions, never overwrites — the diffs are training data.
- **Validators are blind.** They see the Problem Card and the artifact, nothing else.
- **Always validate against the original Problem Card**, never the previous artifact.
- **Loop cap: 3**, then escalate to a human.
- **Every claim is tagged** CONFIRMED / INFERRED / UNKNOWN with a source citation.
- **Behavioral evidence beats testimony** — a rule from an interview alone stays INFERRED until an artifact confirms it.
- **Golden dataset required** — real historical cases with accepted answers; the outcome is tested by replaying them.
- **Defect attribution** — tag defects with the stage that created them, not the one that caught them.

## Model routing

Each agent sets its own model in frontmatter (`model: sonnet` / `opus` / `haiku`).
Edit `agents/*.md` to change routing. Before client work, decide which models may
see raw client data and set the policy in your own fork.

## Fork it

Everything is plain markdown. The role prompts, templates, and checklists are the
IP; the platform is a disposable executor. To adapt: edit `agents/*.md` and
`skills/forge/templates/*`. To port to another LLM: keep the files, write a new
adapter.

## License

MIT
