# How to Update Documentation in a Pull Request

## Purpose

Use this guide when code behavior, operational procedures, or architecture decisions change and documentation must be updated in the same pull request across the `rustdoc` / GitHub Wiki / repo-docs split.

## Preconditions

- You know which behavior changed.
- You can identify the affected documentation surface (`rustdoc`, GitHub Wiki, or `docs/` ADR/SOP/reference pages).
- Your branch contains the code change (if applicable).

## Procedure

1. Refresh submodule wiring and initialize the wiki checkout:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

2. If you will edit wiki pages, refresh the wiki working tree before editing:

```bash
git -C wiki status --short
git -C wiki fetch origin
```

If the wiki checkout is on a local branch, fast-forward it:

```bash
git -C wiki pull --ff-only
```

If the wiki checkout is detached, switch to a local branch tracking the wiki remote default branch before editing (GitHub wikis commonly use `master`):

```bash
git -C wiki switch -c docs/<topic> --track origin/master
```

3. Update `rustdoc` comments (`//!`, `///`) for any changed public Rust APIs.
4. Update relevant GitHub Wiki pages under `wiki/` for tutorial/how-to/explanation changes.
5. Update relevant `docs/` pages when contracts, SOPs, ADRs, tooling, or governance changed.
6. Ensure frontmatter fields are present and accurate for edited `docs/*.md` pages.
7. If architecture changed, create/update an ADR in `docs/adr/`.
8. If OpenAPI surface changed, update `docs/reference/openapi/`.
9. Run local validation from the repository root:

```bash
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

10. If Mermaid diagrams changed and you want a targeted rerun:

```bash
cargo xtask docs mermaid
```

11. When wiki content changed:
   - commit the changes in `wiki/`
   - return to the main repo and stage `wiki/` (submodule pointer update)
   - include the `wiki/` pointer update in the same PR as the related code/docs changes
12. Complete the rustdoc/wiki/docs checklist items in `.github/pull_request_template.md`.

## Failure Handling

- Missing/invalid wiki structure: update `wiki/Home.md`, `wiki/_Sidebar.md`, or required category pages and rerun `cargo xtask docs wiki`.
- Rustdoc warnings/errors: fix docs comments, intra-doc links, or doctest examples and rerun rustdoc commands.
- Missing frontmatter fields: add required metadata and rerun validation.
- Stale `last_reviewed`: review the content and set a new date if still accurate.
- Broken internal links: correct paths or anchors before requesting review.
- Detached `wiki/` HEAD during editing: switch to a local branch tracking the wiki default branch before committing.

## Output

A pull request with code + rustdoc + wiki/docs documentation changes reviewed together, with the `wiki/` submodule pointer updated when wiki pages changed.
