# Tutorial: First Documentation Change

Goal: make one small documentation change using the current project documentation system (wiki hub + `rustdoc` + formal artifacts in `docs/`) and validate it locally.

## What You Will Learn

- how the wiki is organized with Diataxis
- where formal artifacts live (wiki vs `rustdoc` vs `docs/`)
- how to update the wiki submodule safely in a PR
- how to run the local docs checks

## Prerequisites

- repository clone with Rust toolchain installed
- wiki submodule initialized
- a small documentation change to make (wording, link, example, or artifact index update)

## Steps

1. Open [Home](Home) and identify the correct target category for your change.
2. If your change is about exact facts or artifact inventory, use [Reference](API-Reference-(rustdoc)).
3. Refresh the wiki submodule and confirm status:

```bash
git submodule sync --recursive
git submodule update --init --recursive
git -C wiki status --short
```

4. Make one small change in the appropriate place:
   - wiki page under `wiki/` for tutorial/how-to/explanation/reference navigation content
   - Rust source comments for API behavior (`rustdoc`)
   - `docs/adr/*` or `docs/sop/*` for formal decisions/procedures
5. If you edited the wiki, update or verify the relevant registry/index page (for example [Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)).
6. Run local validation:

```bash
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

7. Commit wiki changes inside `wiki/` first (if any), then stage the `wiki/` submodule pointer in the main repo PR.

## Validation Checklist

- [ ] Page is in the correct Diataxis category
- [ ] Cross-links point to the right category/index pages
- [ ] `cargo xtask docs wiki` passes
- [ ] `cargo doc --workspace --no-deps` passes (when rustdoc changed)
- [ ] `cargo test --workspace --doc` passes (when rustdoc examples changed)

## Next Steps

- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
- [Contributing Standards](Contributing-to-Docs)
