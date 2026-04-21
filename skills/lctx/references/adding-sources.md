# Adding a source

See `schema.md` for the `sources.json` shape.

## Universal steps

1. Parse user intent. Determine `name`, `type`, optional `ref`, and `description`.
   - Derive `name` from the URL/path basename if not given (kebab-case, strip extension). Validate against `^[a-z0-9][a-z0-9-]*$`; reject otherwise.
   - Infer `type`:
     - `https://*` ending in `.txt`/`.md`/`llms-full.txt` → `docs`, **unless** the URL is a GitHub/GitLab HTML page (e.g. `github.com/*/blob/*`). In that case stop and ask the user to provide either the raw URL (for `docs`) or the repo URL (for `git`).
     - other `https://*` or `git@*:*` → `git`
     - local path pointing to a file → `file`
     - local path pointing to a directory → `directory`
   - Ask the user for a `description` if none is provided. One short sentence.
2. Read `~/.config/lctx/sources.json`. If the file is missing, create it first with `{"version": 1, "sources": []}`.
3. If an entry with the same `name` already exists, stop and tell the user. Suggest refresh (`references/refreshing.md`) as an alternative. Do not auto-execute.
4. Perform type-specific work (below).
5. Append the new entry to `sources` with `lastUpdated` set to the current UTC ISO-8601 timestamp (seconds precision).
6. Write `sources.json` back. Preserve unknown top-level fields. 2-space indent. Trailing newline.
7. Confirm to the user: name, type, path, and size for git/docs.

## Per-type

### git

```bash
mkdir -p ~/.config/lctx/sources/git
git clone --depth 1 ${ref:+--branch "$ref"} "$url" ~/.config/lctx/sources/git/"$name"
```

- Treat `ref` as a commit SHA when it matches `^[0-9a-f]{7,40}$` and is not a known tag/branch. For SHAs, `--depth 1 --branch` will not work; use `git clone --filter=blob:none "$url" <path> && git -C <path> checkout <sha>` instead (full history, no blobs).
- On clone failure, report the error and do NOT touch `sources.json`.

### docs

```bash
mkdir -p ~/.config/lctx/sources/docs
curl -fsSL "$url" -o ~/.config/lctx/sources/docs/"$name".txt
```

- On non-2xx, delete any partial file and report the error. Do NOT touch `sources.json`.

### file

- Verify the path exists and is a regular file. If not, stop and report.
- Do not copy. Store the canonical absolute path (expand `~`, resolve `.` and `..`) in `path`.

### directory

- Verify the path exists and is a directory. If not, stop and report.
- Do not copy. Store the canonical absolute path (expand `~`, resolve `.` and `..`) in `path`.

## Reporting

After success, print a one-line confirmation:

> Added source `<name>` (`<type>`) at `<path>`.
