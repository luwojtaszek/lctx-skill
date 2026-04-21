# lctx storage schema

## On-disk layout

```
~/.config/lctx/
├── sources.json              # source index (this file owns the sources list)
└── sources/
    ├── git/<name>/           # one cloned repo per git source
    └── docs/<name>.txt       # one fetched blob per docs source
```

`file` and `directory` sources are registered by absolute path only. Never copied, never mutated.

## sources.json

If the file does not exist, create it with `{"version": 1, "sources": []}`.

```json
{
  "version": 1,
  "sources": [
    {
      "name": "langchain",
      "type": "git",
      "url": "https://github.com/langchain-ai/langchain",
      "ref": "v0.3.0",
      "path": "/Users/me/.config/lctx/sources/git/langchain",
      "description": "LangChain Python framework",
      "lastUpdated": "2026-04-10T12:00:00Z"
    },
    {
      "name": "bun",
      "type": "docs",
      "url": "https://bun.sh/llms-full.txt",
      "path": "/Users/me/.config/lctx/sources/docs/bun.txt",
      "description": "Bun runtime docs (llms-full)",
      "lastUpdated": "2026-04-11T09:00:00Z"
    },
    {
      "name": "internal-notes",
      "type": "file",
      "path": "/Users/me/notes/architecture.md",
      "description": "Personal architecture notes",
      "lastUpdated": "2026-04-01T08:00:00Z"
    },
    {
      "name": "work-monorepo",
      "type": "directory",
      "path": "/Users/me/work/monorepo",
      "description": "Work monorepo - docs and examples",
      "lastUpdated": "2026-04-12T10:00:00Z"
    }
  ]
}
```

## Field rules

| Field         | Required for       | Notes                                                                                 |
|---------------|--------------------|---------------------------------------------------------------------------------------|
| `name`        | all                | unique; must match `^[a-z0-9][a-z0-9-]*$`; used as directory/filename                 |
| `type`        | all                | `git` \| `docs` \| `file` \| `directory`                                              |
| `url`         | `git`, `docs`      | remote source                                                                         |
| `ref`         | `git` optional     | tag/branch/commit; omitted = default branch                                           |
| `path`        | all                | absolute, fully expanded (no `~`); canonical on write                                 |
| `description` | all                | short, human-readable; used to pick sources for a query                               |
| `lastUpdated` | all                | ISO-8601 UTC; for file/directory reflects registration/refresh, not filesystem mtime  |

## Invariants

- Names are unique within `sources`.
- `name` is safe for shell/filesystem: lowercase alphanumerics and `-` only. Reject anything with `/`, `..`, whitespace, or a leading `-`/`.`.
- On write: write to `sources.json.tmp`, then atomic rename to `sources.json`. 2-space indent, trailing newline.
- On read: preserve unknown top-level fields verbatim (forward compat).
