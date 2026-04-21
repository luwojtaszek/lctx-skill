# lctx skill

Local context store for AI coding agents. Manages git repos, docs, files, and directories under `~/.config/lctx/` and answers questions from them via a scoped subagent — keeping raw sources out of the main conversation.

Works in any agent that supports the [Agent Skills](https://agentskills.io) standard. Tested with Claude Code; portable to Codex CLI, Gemini CLI, Cursor CLI, and opencode.

## Install

### Claude Code (personal)

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/lctx ~/.claude/skills/
```

Or, once published on skills.sh:

```bash
curl -fsSL https://skills.sh/install/lctx | bash
```

### Claude Code (project)

Copy the `.claude/skills/lctx/` directory into your project.

### Other agents

Drop the `lctx/` directory into your agent's skill location. See your agent's docs.

## Usage

Ask the agent naturally:

- `add https://github.com/langchain-ai/langchain as a source named langchain at v0.3.0`
- `refresh bun`
- `how do I create a ToolLoopAgent? use lctx`
- `remove the langchain source`

## Storage

Everything lives under `~/.config/lctx/`:

```
~/.config/lctx/
├── sources.json
└── sources/
    ├── git/<name>/
    └── docs/<name>.txt
```

`file` and `directory` sources are referenced by absolute path; the skill never copies or modifies them.

## Migrating from the old lctx CLI

The old Bun-based `lctx` CLI wrote `~/.config/lctx/config.json` (different shape). The skill uses `~/.config/lctx/sources.json` — both files can coexist. To migrate, open `config.json`, copy the `sources` array, and save it as `sources.json` with the schema in `references/schema.md`. No automated migration.

## License

MIT
