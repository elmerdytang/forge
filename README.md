# FORGE — Qoder Plugin

A document-driven, multi-agent delivery pipeline for client engagements. Give it a client problem plus discovery material; it produces a validated Problem Card, a Rules & Context Pack, a custom framework, and a delivered system — with blind validators between every stage, human gates, and per-stage metrics.

**F**rame the problem → **O**btain context → **R**econcile (validate) → **G**enerate framework → **E**xecute outcome

## Install

This plugin is distributed from a **private** repo whose root is the plugin itself. Qoder installs local plugins through its UI, not the CLI:

1. **Get the plugin folder** — either use the one already at `plugins/forge/` in this repo, or clone the standalone repo into a new project:
   ```bash
   git clone https://github.com/elmerdytang/forge.git forge-plugin   # add --branch v2.0.0 to pin
   ```
2. **Import it into Qoder** — open the Marketplace (bottom of the Quest sidebar, or Qoder Settings → Plugins), click **+ Create Plugin**, and select **import from a local folder**. Point it at the plugin folder.
3. **Choose scope** — **User level** makes FORGE available in every project; **Project level** limits it to the current project.
4. **Verify** — type `/forge` in chat; it should autocomplete. The 12 agents auto-trigger from their descriptions.

### Branches

| Ref | Contents |
| --- | -------- |
| `main` | This Qoder plugin, `.qoder-plugin/plugin.json` at root — the installable artifact |
| `v2.0.0` | Tag pinning the current release of `main` |
| `claude` | Full upstream source distribution: Claude Code plugin plus the `qoder/` port |
| `claude-v1` | Original v1.0.0 snapshot — 5 agents, Phase 1 only, preserved for history |

## Use

```
/forge <client> — <problem in 2-3 sentences>     # Phase 1: problem → context → framework
/forge-build                                     # Phase 2: proposal → spec → schema → UI → UAT
```

The 12 agents also auto-trigger from their descriptions; you normally invoke only the two orchestrator skills.

Engagement artifacts are written to `forge/clients/<client>/<engagement>/` in whatever project you run from. **That folder holds raw client material — keep it out of version control.**

You appear at: **Gate A** (is this the real problem?), **context questions** (only if blocking unknowns surface), **the client signature** (proposal), **Gate C** (ADR review, ~10 min), and **Gate D** (run the UAT script). Everything else runs unattended.

## What's inside

### Skills — 2 user-invocable workflows

| Skill | Role |
| ----- | ---- |
| `forge` | Phase 1 orchestrator: sequencing, gates, loop caps, bookkeeping |
| `forge-build` | Phase 2 orchestrator: proposal → spec → schema → migration ∥ UI → UAT → acceptance |

These are separate skills because they have different triggers, preconditions, and outputs. `forge-build` refuses to start without a passing `03-framework` artifact.

### Agents — 12 execution roles

| Agent | Role |
| ----- | ---- |
| `forge-problem` | Stage 1 — root-cause analysis + outside-in research → Problem Card |
| `forge-context` | Stage 2 — rules catalog, data dictionary, golden dataset |
| `forge-framework` | Stage 4 — industry-acronym framework + traceability matrix |
| `forge-outcome` | Stage 6 — builds the deliverable, self-replays golden cases |
| `forge-validator` | V1/V2/V3 — blind validation against the original Problem Card |
| `forge-cfo` | Prices proposals against quantified pain; costs ADRs; gate advisor |
| `forge-cto` | Spec + ADRs from framework + reference architecture |
| `forge-ubp-payments` | CTO's UnionBank payments specialist: spec + build of collection, disbursement and reconciliation; carries field notes from the Ice Lang QR Ph build |
| `forge-data-engineer` | Schema and business-rules implementation |
| `forge-migration` | Legacy data ingest + reconciliation report |
| `forge-uiux` | Workflow-first UI from framework method steps |
| `forge-build-validator` | V4/V5 — blind validation for the build phase |
| `forge-debugger` | Bug triage from UAT and production; visual sweeps |

Agents are execution roles behind the two orchestrators, so they live in `agents/` rather than being exposed as separate skills.

### Bundled support files

```
skills/forge/templates/            problem-card, context-pack, framework, research-brief, scorecard.json
skills/forge-build/templates/      proposal, spec, uat-script, bug-report, acceptance-certificate, visual-sweep
skills/forge-build/references/     reference-architecture.md
```

## Path convention

**All bundled paths are relative to the plugin root** — `./skills/forge/templates/problem-card.md`, not a skill-local path. Both orchestrators and all 12 agents use this single form, so a path handed from an orchestrator to an agent resolves the same way on both sides.

This was a real bug in the pre-plugin layout: agents referenced `./qoder/../skills/...` while the orchestrators referenced `./skills/...`, and neither resolved because the templates were never copied to the referenced location. Normalized here.

## Design rules

- **Artifacts are append-only.** Versions, never overwrites — the diffs are training data.
- **Validators are blind.** They see the Problem Card and the artifact under review, nothing else.
- **Always validate against the original Problem Card**, never the previous artifact — drift approved against a drifted baseline is how pipelines fail while every gate shows green.
- **Loop cap: 3**, then `NEEDS_HUMAN` and stop.
- **Every claim is tagged** CONFIRMED / INFERRED / UNKNOWN with a source citation.
- **Behavioral evidence beats testimony** — a rule from an interview alone stays INFERRED until an artifact confirms it.
- **Golden dataset required** — 10–20 real historical cases with the client's accepted answers; the outcome is tested by replaying them.
- **Defect attribution** — tag defects with the stage that created them, not the one that caught them.
- **No signature, no spec.** The client signs exactly twice: proposal and acceptance.
- **Evidence before PASS** — a PASS on runnable work carries the command and its real output from this run, or it is a FAIL.
- **Test first, from the golden cases** — build agents write the failing test before the code; expected values come from the golden dataset, never from the code.
- **The build follows a plan** — `06c-build-plan` breaks the build into small tasks tied to spec sections; deviations stop for a human, they are never decided in the build.

The last three rules adapt ideas from [Superpowers](https://github.com/obra/superpowers)
by Jesse Vincent (MIT License), rewritten to fit FORGE's gates and document contract.

## Model routing

Each agent may set `model:` in its frontmatter, or you can assign models in Qoder via **Quest view → Setting → Agents → Change Model**. Suggested split, to be replaced by measured evidence:

| Agents | Suggested | Why |
| ------ | --------- | --- |
| `forge-problem`, `forge-framework`, `forge-cto` | strongest available | judgment-heavy: root cause, framework design, architecture |
| `forge-validator`, `forge-build-validator` | strong | a lenient validator is worse than none |
| `forge-context`, `forge-data-engineer`, `forge-uiux`, `forge-migration` | mid | structured extraction and generation |
| `forge-debugger`, `forge-cfo` | mid | method-driven, checklist-bound |

**Before client work:** decide which models may see raw client data and set that policy per agent.

## Provenance

Converted from the local FORGE source distribution at `../../forge-plugin/`, which ships a Claude Code plugin (`.claude-plugin/`, `agents/`, `skills/`) plus a Qoder port (`qoder/`). That source is published on the [`claude` branch](https://github.com/elmerdytang/forge/tree/claude) of this same repo. MIT licensed.

**Adapted during conversion:**
- `qoder/skills/forge.md` → `skills/forge/SKILL.md`; `qoder/skills/forge-build.md` → `skills/forge-build/SKILL.md`
- Templates and reference architecture copied from `skills/forge/` and `skills/forge-build/` into the corresponding skill folders
- `./qoder/../skills/` → `./skills/` in 6 agent files (`forge-context`, `forge-cto`, `forge-debugger`, `forge-framework`, `forge-problem`, `forge-uiux`)
- Added `version`, `user-invocable`, and `argument-hint` frontmatter to both skills; added the path-convention note

**Not carried over:** `.claude-plugin/` manifests, `README.md`, `WORKFLOW.md`, `SETUP.md`, and `LICENSE` stay with the upstream source distribution on the `claude` branch — they describe Claude Code packaging and publishing, not this plugin. `WORKFLOW.md` is worth reading there for the full end-to-end narrative.

**Nothing omitted that the plugin references.** Every template and reference path declared in a skill or agent file exists in this package.

## Keeping it in sync

The upstream source at `../../forge-plugin/` remains the editing surface for role prompts. After changing an agent prompt or template there, re-copy into this plugin and re-apply the path normalization above. The role prompts, templates, and document contract are the IP; the platform is a disposable executor.

Both published branches are `git subtree` splits of the BBVI working copy, so republishing is two commands from the BBVI repo root — no manual file shuffling:

```bash
git branch -D forge-dist forge-claude                      # split refuses an existing branch
git subtree split --prefix="plugins/forge" -b forge-dist   && git push forge forge-dist:main
git subtree split --prefix="forge-plugin"  -b forge-claude && git push forge forge-claude:claude
```

Repeat splits reuse git's cached commit mapping, so republishing **fast-forwards** — no `--force` needed. Force was only required for the very first push, which replaced v1's unrelated history on `main`.

Tag a release by pushing the split commit to a tag ref; add `--force` only when moving an existing tag:

```bash
git push forge forge-dist:refs/tags/v2.1.0
```
