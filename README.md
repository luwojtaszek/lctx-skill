# lctx skill

Local context store for AI coding agents. Pins git repos, docs, and local files under `~/.config/lctx/` and answers questions from them via a scoped subagent - keeping raw sources out of main context.

Skill port of the [lctx CLI](https://github.com/luwojtaszek/lctx). Same store root, separate skill index, no Bun runtime required. Works in any agent that reads [Agent Skills](https://agentskills.io) (Claude Code, Codex, Cursor, Gemini CLI, opencode).

## Install

### Claude Code custom marketplace

```
/plugin marketplace add luwojtaszek/lctx-skill
/plugin install lctx@lctx
```

### Codex plugin marketplace

```bash
codex plugin marketplace add luwojtaszek/lctx-skill
```

Then open `/plugins` in Codex CLI and install `lctx`.

### Claude Code manual

```bash
mkdir -p ~/.claude/skills
cp -r skills/lctx ~/.claude/skills/
```

### Codex CLI / Cursor / opencode manual

```bash
mkdir -p ~/.agents/skills
cp -r skills/lctx ~/.agents/skills/
```

See [`.codex/INSTALL.md`](.codex/INSTALL.md) for symlink variant.

### Any agent via skills.sh

```bash
npx skills add luwojtaszek/lctx-skill
```

Auto-detects installed agents and drops the skill in the right place.

## Usage

Ask the agent naturally:

- `add https://github.com/langchain-ai/langchain as a source named langchain at v0.3.0`
- `refresh bun`
- `how do I create a ToolLoopAgent? use lctx`
- `remove the langchain source`

## Storage

```
~/.config/lctx/
├── sources.json
└── sources/
    ├── git/<name>/
    └── docs/<name>.txt
```

`file` and `directory` sources are referenced by absolute path; the skill never copies or modifies them.

## Relationship to the lctx CLI

This skill and the [lctx CLI](https://github.com/luwojtaszek/lctx) share the same on-disk store. Different index files:

- CLI writes `~/.config/lctx/config.json`
- Skill writes `~/.config/lctx/sources.json`

They can coexist. To migrate, copy the `sources` array from `config.json` into `sources.json` (see [`skills/lctx/references/schema.md`](skills/lctx/references/schema.md)).

## License

MIT
