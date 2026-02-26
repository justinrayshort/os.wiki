# How to Run Local Verification and Docs Checks

Use this guide to run the project's standard verification workflows before opening or updating a pull request.

## Outcome

You run the appropriate combination of Rust checks, docs checks, and rustdoc validation for your change scope.

## Quick Selection

- Small code change -> `cargo verify-fast`
- Larger/merge-ready change -> `cargo verify`
- Docs-focused change -> docs commands below (plus rustdoc checks if APIs/examples changed)
- Wiki edit -> always include `cargo xtask docs wiki`

## Prerequisites

- Rust toolchain installed
- wiki submodule initialized when docs/wiki content is involved

```bash
git submodule update --init --recursive
```

## Standard Fast Path (Recommended)

```bash
cargo verify-fast
```

Use when you want the project's normal fast verification entry point without manually choosing individual checks.

## Full Verification (Pre-merge / Higher Confidence)

```bash
cargo verify
```

Use when behavior changed materially, when preparing for review, or when you need the full project workflow.

## Docs-Focused Validation (Explicit)

Run from the repository root:

```bash
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

### When to add targeted docs checks

- Mermaid changed -> `cargo xtask docs mermaid`
- OpenAPI spec changed -> `cargo xtask docs openapi`
- Audit artifact needed -> `cargo xtask docs audit-report --output .artifacts/docs-audit.json`

## Core Cargo Checks (When You Need Granular Control)

```bash
cargo check --workspace
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets
```

## Prototype/Web-Specific Commands

```bash
cargo web-check
cargo web-build
cargo dev build
```

See [Reference: Commands and Verification](Reference-Commands-and-Verification) for the command catalog and when to use each entry point.

## Failure Triage

- `docs wiki` failure -> missing/renamed required wiki pages or sidebar/home content drift
- `docs all` failure -> docs frontmatter, links, SOP headings, Mermaid/OpenAPI validation
- `cargo doc` / doctest failure -> broken intra-doc links or stale examples
- `verify-fast` / `verify` failure -> inspect the first failing sub-step and rerun targeted commands

## Related Pages

- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
