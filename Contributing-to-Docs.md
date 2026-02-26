# Contributing to Docs

This project splits documentation responsibilities between `rustdoc` (API/reference) and the GitHub Wiki (tutorials, how-to guides, explanations).

## Version Control Workflow (GitHub Wiki Best Practice)

- The wiki is tracked in the main repository as the `wiki/` git submodule.
- Initialize or update it after cloning:

```bash
git submodule update --init --recursive
```

- Make wiki edits inside `wiki/` and review them alongside code changes.
- When wiki content changes, the main repo PR must include the updated `wiki/` submodule pointer.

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

## Review and PR Requirements

- Code review must verify both layers when API behavior changes:
  - rustdoc coverage is updated for impacted public items
  - wiki pages are updated (or explicitly marked N/A)
- Use the main repo PR checklist to record rustdoc/wiki updates.

## Local Validation

Run the standard checks from the main repo root:

```bash
python3 scripts/docs/validate_docs.py wiki
cargo doc --workspace --no-deps
cargo test --workspace --doc
```
