# lctx skill

Local context store for AI coding agents. Pins git repos, docs, and local files under `~/.config/lctx/` and answers questions from them via a scoped subagent - keeping raw sources out of main context.

Skill port of the [lctx CLI](https://github.com/luwojtaszek/lctx). Same store root, separate skill index, no Bun runtime required. Works in any agent that reads [Agent Skills](https://agentskills.io) (Claude Code, Codex, Cursor, Gemini CLI, opencode).

## Use cases

Reach for lctx when you want the agent grounded in *specific* code or docs instead of its training memory:

- **Cross-repo integration** — Frontend dev registers the private backend repo as a `directory` source. The agent pulls real endpoint shapes, DTOs, and auth flows on demand instead of you copy-pasting.
- **Version-pinned framework / library** — Pin an exact tag or commit of a public framework (`git` with `ref`) or its `llms-full.txt` (`docs`). Code matches the version you actually ship, not whatever the model trained on.
- **Private product knowledgebase** — Add internal RFCs, ADRs, style guides, or product specs as `file`/`directory` sources. Implementations follow your team's rules and vocabulary.
- **Framework migrations and upgrades** — Pin old and new versions side by side (e.g. `react-18` and `react-19`). Ask the agent to diff APIs or port code between them.
- **Internal SDKs and shared libraries** — Register the SDK repo so the agent uses real method signatures and types instead of inventing plausible-looking ones.
- **Large monorepo subset** — Point a `directory` source at a sibling package or service. The scoped subagent reads it; the bytes never bloat your main context.
- **Long-lived design docs** — Add architecture diagrams or design notes as a `file` source so every session implements against the same source of truth.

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
