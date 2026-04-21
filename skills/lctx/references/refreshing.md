# Refreshing sources

See `schema.md` for the `sources.json` shape.

## When to refresh

Two triggers:

1. The user explicitly asks (e.g., "refresh bun", "update langchain").
2. During a query (see `querying.md`), you judge that `lastUpdated` is old enough that the answer quality might suffer. There is no fixed threshold — weigh (a) how fast the source moves (a versioned release vs. `main`), (b) how far back `lastUpdated` is, (c) whether the question is about recent changes.

When in doubt, ask the user first. Never refresh silently — git fetches can be expensive on large repos, and `curl` can be slow on large docs.

## Pre-refresh announcement

Before executing, tell the user exactly what you are about to do and why:

> Source `langchain` was last updated 45 days ago and the question asks about a feature introduced this month. I'll `git fetch` to update it. OK?

Wait for confirmation unless the user already said "refresh X" explicitly.

## Per-type

### git

lctx-owned clones are assumed pristine (nobody edits them). First, sanity-check that assumption — `git status --porcelain` catches modifications, staged changes, and untracked files in one shot:

```bash
path=~/.config/lctx/sources/git/<name>
[ -z "$(git -C "$path" status --porcelain)" ] || { echo "dirty clone at $path — stop and ask the user"; exit 1; }
```

Then fetch and update. Two cases:

**With a pinned `ref` (tag/branch/commit):**

```bash
git -C "$path" fetch origin "$ref"            # no --depth here; shallow fetch of a specific ref is brittle
git -C "$path" checkout "$ref"
```

**Without a pinned `ref` (track the default branch):**

```bash
default=$(git -C "$path" symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@')
git -C "$path" fetch origin "$default"
git -C "$path" checkout "$default"
git -C "$path" reset --hard "origin/$default"
```

If the existing clone is shallow and the new `ref` is unreachable, delete and re-clone from scratch (easier than repairing a shallow clone).

### docs

```bash
curl -fsSL "$url" -o ~/.config/lctx/sources/docs/<name>.txt
```

If the download fails, **do not** leave a truncated file behind. Either restore the previous version (if you can) or delete the partial and stop.

### file

1. Verify the registered path still exists.
2. If missing, warn the user and offer to remove the entry (see `removing-sources.md`). Do not auto-remove.
3. If present, bump `lastUpdated` in `sources.json`.

### directory

Same as `file`.

## After refresh

Update `lastUpdated` to the current UTC ISO-8601 timestamp and write `sources.json` back.

Report:

> Refreshed source `<name>`. `lastUpdated = <new timestamp>`.
