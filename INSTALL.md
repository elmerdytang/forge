# Install FORGE (team guide)

FORGE is a Claude Code plugin: `/forge` (Phase 1) and `/forge-build` (Phase 2).

## Before you start
1. Claude Code installed and signed in with your company Claude account.
2. No GitHub access request needed: `elmerdytang/forge` is a public repo.
3. Git can reach GitHub from your terminal. Check with: `gh auth status` (or a working SSH key).

## Install (terminal)
Start Claude Code (`claude`), then run:

```
/plugin marketplace add elmerdytang/forge
/plugin install forge@forge
```

Restart Claude Code, then check:
- `/plugin` lists `forge` as installed.
- Typing `/forge` and `/forge-build` shows both commands.

## Update
```
/plugin marketplace update forge
```

## Troubleshooting
- "Repository not found": check the repo name and your network.
- Commands missing after install: restart Claude Code, then run `claude --debug` and look for "loading plugin".
- Still stuck: send Elmer the debug lines.

## Not included
The GCash mini program and APK inspector helper skills are optional and not bundled. FORGE skips those steps when they are missing.
