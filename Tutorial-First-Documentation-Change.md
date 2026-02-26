# Tutorial: First Documentation Change

Goal: make a small documentation update across the split documentation system (`rustdoc`, GitHub Wiki, and repo-native `docs/` governance pages), validate it locally, and prepare a pull request.

## What You Will Do

1. Update one `rustdoc` comment or one wiki page.
2. Run documentation validation (wiki + repo docs + rustdoc doctests).
3. Confirm links/examples resolve.
4. Prepare a PR with the documentation change (including the `wiki/` submodule pointer when wiki content changed).

## Prerequisites

- Local clone of the repository
- Rust toolchain available (`cargo`)
- Wiki submodule initialized

## Steps

1. Open [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request) for the full procedure.
2. Initialize and refresh the wiki submodule if needed:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

3. Make one small change in either:
   - a `rustdoc` comment in `crates/**.rs`, or
   - a wiki page under `wiki/`
4. Run from the repository root:

```bash
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

5. Review the output and fix any validation failures.
6. If you changed `wiki/`, commit the wiki change in the `wiki/` repository, then stage the updated `wiki/` submodule pointer in the main repository PR.
7. Commit your documentation change in the same commit or PR as the related code change.

## What Just Happened

You used the same validation and review path as production changes. This is the core documentation-as-code workflow for the `rustdoc` + GitHub Wiki documentation system.
