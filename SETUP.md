# Publishing this plugin

## 1. Change the owner fields (only edit needed)

If your GitHub username is not `elmerdytang`, replace it everywhere:

```bash
grep -rl "elmerdytang" . | xargs sed -i '' 's/elmerdytang/YOUR-USERNAME/g'   # macOS
grep -rl "elmerdytang" . | xargs sed -i    's/elmerdytang/YOUR-USERNAME/g'   # Linux
```

Files affected: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `README.md`.

## 2. Push to GitHub

```bash
git init
git add .
git commit -m "FORGE delivery pipeline v1.0.0"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/forge.git
git push -u origin main
```

The repo must be **public** for `/plugin marketplace add` to reach it (or you
need git credentials configured for a private repo).

## 3. Install it anywhere

```
/plugin marketplace add YOUR-USERNAME/forge
/plugin install forge@forge
```

Verify: `/plugin` lists it, and `/forge` is available. If components don't load,
run `claude --debug` and look for "loading plugin" lines.

## 4. Ship updates

```bash
# bump "version" in .claude-plugin/plugin.json, then:
git commit -am "v1.1.0: <what changed>"
git push
```

Users pull updates with `/plugin marketplace update forge`.

## Gotchas

- `author` and `owner` must be **objects** with a `name` field, not plain strings.
- Keep both JSON files inside `.claude-plugin/` at the repo root.
- `"source": "./"` means the plugin lives in the same repo as the marketplace file.
- Bump the version on every change or clients may serve cached copies.
