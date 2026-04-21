# Install lctx in Codex CLI

Codex auto-discovers skills in `~/.agents/skills/`.

## Plugin marketplace

```bash
codex plugin marketplace add luwojtaszek/lctx-skill
```

Then open `/plugins` in Codex CLI and install `lctx`.

## One-liner (symlink)

```bash
git clone https://github.com/luwojtaszek/lctx-skill ~/.codex/lctx-skill
mkdir -p ~/.agents/skills
ln -s ~/.codex/lctx-skill/skills/lctx ~/.agents/skills/lctx
```

## Or copy

```bash
mkdir -p ~/.agents/skills
cp -r skills/lctx ~/.agents/skills/lctx
```

Verify:

```bash
ls ~/.agents/skills/lctx/SKILL.md
```

Codex picks it up on next session. Invoke with `$lctx` or naturally (e.g. `lctx add https://github.com/...`).
