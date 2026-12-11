# Install FORGE (team guide)

FORGE is a Claude Code plugin: `/forge` (Phase 1) and `/forge-build` (Phase 2).

## Before you start
1. Claude Code installed and signed in with your company Claude account.
2. GitHub access to `elmerdytang/forge` (private repo). Ask Elmer to add you as a collaborator.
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
- "Repository not found": you are not a collaborator yet, or Git is not signed in to GitHub.
- Commands missing after install: restart Claude Code, then run `claude --debug` and look for "loading plugin".
- Still stuck: send Elmer the debug lines.

## Not included
The GCash mini program and APK inspector helper skills are optional and not bundled. FORGE skips those steps when they are missing.
