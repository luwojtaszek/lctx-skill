# Removing a source

See `schema.md` for the `sources.json` shape.

## Steps

1. Read `~/.config/lctx/sources.json`. If the file is missing, there is nothing to remove — tell the user.
2. Find the entry by `name`.
   - On miss: stop, tell the user, list existing names.
   - On ambiguity (should not happen, names are unique): stop and report the inconsistency.
3. Delete on-disk storage **only** for types lctx owns. Before any `rm`, canonicalize the target and verify it stays inside `~/.config/lctx/sources/`:
   ```bash
   target=$(cd "$(dirname "$p")" 2>/dev/null && pwd)/$(basename "$p")
   case "$target" in "$HOME/.config/lctx/sources/"*) :;; *) echo "refuse to rm outside store: $target"; exit 1;; esac
   ```
   - `git` → `rm -rf ~/.config/lctx/sources/git/<name>`
   - `docs` → `rm -f ~/.config/lctx/sources/docs/<name>.txt`
   - `file` → **do not delete**. The underlying file is user-owned.
   - `directory` → **do not delete**. The underlying directory is user-owned.
4. Rewrite `sources.json` without the removed entry. Preserve unknown top-level fields. 2-space indent. Trailing newline.
5. Confirm to the user:
   > Removed source `<name>`. On-disk storage cleaned: `<yes|no — path left untouched because it is user-owned>`.

## Safety

- Never `rm -rf` a path that is not under `~/.config/lctx/sources/`. If the entry's `path` does not resolve within that subtree for a `git` or `docs` type, stop and report — something is inconsistent and the user should investigate before destructive action.
- For `file` and `directory` types, never delete the underlying path regardless of where it lives — even if it happens to point inside `~/.config/lctx/sources/`. These types only remove the index entry.
