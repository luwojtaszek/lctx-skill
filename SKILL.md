---
name: lctx
description: Manage a local context store (git repos, docs, private files) under ~/.config/lctx/ and answer questions from those sources via a scoped subagent. Use when the user asks about a specific library version, a private/internal package, pinned documentation, or wants version-deterministic context.
allowed-tools: Bash(git *) Bash(curl *) Bash(mkdir *) Bash(rm *) Bash(test *) Read Write Edit Glob Task Agent
---

# lctx — local context store

Teach the agent to manage a local store of context sources (git repos, docs, private files, directories) and answer questions from those sources using a scoped subagent. Keeps raw sources out of the main conversation.

## Storage contract

- Index: `~/.config/lctx/sources.json`
- Blobs: `~/.config/lctx/sources/git/<name>/` and `~/.config/lctx/sources/docs/<name>.txt`
- `file` and `directory` sources are registered by absolute path; never copied.

Full schema in `references/schema.md`.

## Current sources index

Before picking a workflow, read `~/.config/lctx/sources.json` with your host's file-read tool (Claude Code: `Read`). If the file does not exist, treat the index as `{"version": 1, "sources": []}` and tell the user the store is empty. Do not `cat` it through a shell unless your host has no file-read tool.

## Decision flow

The user's request determines which workflow to run. Pick one:

1. **List** → read `sources.json` (preloaded above in Claude Code; read the file first in other hosts) and print a table of `name`, `type`, `description`, `lastUpdated`. No reference file needed.
2. **Add a source** → load `references/adding-sources.md` and follow it.
3. **Remove a source** → load `references/removing-sources.md` and follow it.
4. **Refresh a source** → load `references/refreshing.md` and follow it.
5. **Query (answer a question)** → load `references/querying.md` and follow it. **This is the default for any information request.**

## Critical rules

- Never read raw source files from the main conversation if you can spawn a scoped subagent instead. See `references/querying.md`.
- Never delete files outside `~/.config/lctx/sources/`. For `file` and `directory` sources, entries go away but the underlying paths stay.
- Before any potentially expensive operation (git fetch on a large repo, curl on a large docs blob), tell the user what you are about to do and wait for confirmation unless they already authorized it.
- On first access the host will prompt for filesystem permission on `~/.config/lctx/`. Let the native prompt handle it — do not attempt to patch host config files.

## Reference files

- `references/schema.md` — `sources.json` shape and invariants
- `references/adding-sources.md` — add a `git`/`docs`/`file`/`directory` source
- `references/removing-sources.md` — remove an entry safely
- `references/refreshing.md` — refresh + staleness judgment
- `references/querying.md` — spawn a scoped subagent per query

Load a reference file on demand the first time you need it in a session.
