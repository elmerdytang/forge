# FORGE for Qoder

Same pipeline, same artifacts, same IP — Qoder-native packaging. Because every
FORGE agent is a plain markdown role prompt, porting is a frontmatter change,
not a rewrite. This is the "Frameworks over Agents" principle paying off: the
platform is a disposable executor.

## Install

**Per project** (recommended — engagements live in a project folder):
```
cp -r qoder/agents  <your-project>/.qoder/agents
cp -r qoder/skills  <your-project>/.qoder/skills
cp -r skills/forge/templates skills/forge-build/templates skills/forge-build/references  <your-project>/forge-lib/
```

**Global** (all projects): copy `qoder/agents/*` to `~/.qoder/agents/` instead.

Then in Qoder chat: `/forge <client> — <problem>` to start, `/forge-build` after
Gate A. Agents also auto-trigger from their descriptions.

## Model routing (set per agent)

Qoder assigns models in **Quest view → Setting → Agents → Change Model**, or via
a `model:` line in the agent frontmatter. Suggested split, to be replaced by
measured evidence:

| Agents | Suggested | Why |
|---|---|---|
| forge-problem, forge-framework, forge-cto | strongest available | judgment-heavy: root cause, framework design, architecture |
| forge-validator, forge-build-validator | strong | a lenient validator is worse than none |
| forge-context, forge-data-engineer, forge-uiux, forge-migration | mid | structured extraction and generation |
| forge-debugger, forge-cfo | mid | method-driven, checklist-bound |

## Prove it before client work — the cross-platform consistency test

Do NOT assume Qoder-run stages match Claude-run stages. Run the SAME Problem
Card through both platforms and diff the outputs. Divergence tells you which
stages are model-sensitive (expect Problem framing and validation strictness).
This is the repeat-run consistency metric from the FORGE scorecard, applied
across platforms — and it settles model selection with evidence instead of
opinion. Record results in the engagement scorecard as `platform_diff`.

## Differences from the Claude Code package

- `${CLAUDE_PLUGIN_ROOT}` → relative paths (templates/references live in the repo).
- Subagents are invoked as `/agent-name`; each has its own context window, so
  blind validation holds.
- Qoder agents declare `tools:` explicitly (done in each file); tighten further
  if you want a stricter least-privilege posture.
- Optional: add `skills:` / `mcpServers:` lines per agent to grant Qoder skills
  or MCP servers.
- Hooks exist in Qoder (`docs.qoder.com/extensions/hooks`) — a route to Tier-2
  automation (fire the next stage on artifact write) if you go that way there.
