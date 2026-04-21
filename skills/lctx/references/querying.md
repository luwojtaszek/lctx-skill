# Querying sources

See `schema.md` for the `sources.json` shape.

This is the workflow that preserves the main reason lctx exists: keeping raw source files **out of main context**. Do not `Read` source files directly from the main agent unless you have no other option.

## Steps

1. Read `~/.config/lctx/sources.json`. If empty or missing, tell the user and suggest adding sources (see `adding-sources.md`).
2. Select sources. Match the user's question against each source's `name` and `description`. Pick the smallest set that plausibly contains the answer. One source is usually enough.
3. If no source looks relevant, tell the user and optionally offer to add one.
4. For each selected source, inspect `lastUpdated`. If it looks stale for this query, follow `refreshing.md` (ask first).
5. **Spawn a scoped subagent** using your host's native mechanism. The subagent receives the user's question and the absolute paths of the selected sources. Instruct it to answer using only those paths.
6. Return **only the subagent's final answer** to the main conversation. Do not paste source file contents into the main context.

## Host-native subagent — find the right primitive

Identify the host you are running in and use its native subagent primitive. Examples (not exhaustive; use whatever is available):

- **Claude Code** → the built-in subagent-spawn tool (named `Task` or `Agent` depending on version). Default to `subagent_type: "general-purpose"` (always available). Use `"Explore"` if supported (read-only, lighter) — fall back to `"general-purpose"` if unsure.
- **Codex CLI** → nested `codex exec` invocation or built-in subtask primitive.
- **Gemini CLI** → sub-agent invocation / nested `gemini -p`.
- **Cursor CLI** → nested `cursor-agent -p` with `--add-dir` per source.
- **opencode** → nested `opencode run`.

If your host has no subagent primitive, **or you are unsure which primitive is appropriate**, fall back to direct reads from the main agent and tell the user:

> Heads up: your host does not have a scoped subagent I can use, so I am reading these files in the main conversation. Main context will grow.

## Subagent prompt template

Pass this to the subagent verbatim (substituting values):

```
You have read-only access to the following local context sources. Answer the user's question using ONLY these sources. Cite file paths for every claim. If the answer is not in these sources, say so explicitly — do not guess.

Sources:
- <name> (<type>): <absolute path> — <description>
- <name> (<type>): <absolute path> — <description>

Question: <user's question>
```

## After the subagent returns

1. Relay its final answer to the user.
2. If the subagent reports "not found in sources," suggest either adding another source or refining the question. Do not fall back to general knowledge without telling the user.
