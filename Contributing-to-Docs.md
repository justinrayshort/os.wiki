# Contributing to Docs

This project splits documentation responsibilities between `rustdoc` (API/reference) and the GitHub Wiki (tutorials, how-to guides, explanations).

## Version Control Workflow (GitHub Wiki Best Practice)

- The wiki is tracked in the main repository as the `wiki/` git submodule.
- Refresh submodule wiring and initialize/update it after cloning:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

- Before editing wiki pages, refresh the wiki working tree and confirm your state:

```bash
git -C wiki status --short
git -C wiki fetch origin
```

- If `wiki/` is on a local branch, fast-forward it with `git -C wiki pull --ff-only`.
- If `wiki/` is detached (common after `git submodule update`), switch to a local branch tracking the wiki default branch (GitHub wikis commonly use `master`) before editing or committing.
- Make wiki edits inside `wiki/` and review them alongside code changes.
- When wiki content changes, the main repo PR must include the updated `wiki/` submodule pointer.
- Commit order for wiki changes:
  - commit changes inside `wiki/`
  - return to the main repo and stage `wiki/` (submodule pointer)
  - include both in the same PR as related code/docs changes

## Navigation and Content Organization

- Keep `Home.md` as the landing page and summary of the Diataxis split.
- Maintain `_Sidebar.md` so major categories are always visible.
- Place tutorial/how-to/explanation content in separate pages by intent (do not mix types in one page).
- Keep API signatures and field tables in rustdoc, then link from wiki pages.

## Synchronization Conventions (Rustdoc <-> Wiki)

- Public API changes:
  - Update rustdoc comments in the same code change.
  - Add or update runnable examples when behavior changes.
  - Fix or add intra-doc links.
  - Update affected wiki pages if developer workflows or user-facing behavior changed.
- Wiki-only wording/rationale changes:
  - Verify linked rustdoc paths still exist.
  - Prefer linking to crate/module/item pages rather than copying implementation details.
- Repo docs (`docs/tutorials`, `docs/how-to`, `docs/explanation`) now serve as validated pointers for migrated maintainer pages; edit the canonical content in the wiki and only update the repo pointer when the canonical page path/name changes.

## Review and PR Requirements

- Code review must verify both layers when API behavior changes:
  - rustdoc coverage is updated for impacted public items
  - wiki pages are updated (or explicitly marked N/A)
- Use the main repo PR checklist to record rustdoc/wiki updates.

## Local Validation

Run the standard checks from the main repo root:

```bash
git submodule sync --recursive
git submodule update --init --recursive
cargo xtask docs wiki
cargo doc --workspace --no-deps
cargo test --workspace --doc
```
