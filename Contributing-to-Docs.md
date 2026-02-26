# Contributing Standards (Code + Docs + Wiki)

This page defines contribution standards for code and documentation so the wiki remains the definitive knowledge hub and formal artifacts stay consistent with implementation.

## Core Rules

- Update documentation in the same PR as behavior, architecture, or process changes.
- Classify wiki pages by Diataxis intent and keep categories separated.
- Keep API signatures and item-level semantics in `rustdoc`, not hand-written wiki tables.
- Keep ADRs and SOPs in repo-native `docs/` and update the wiki registries/indexes when those artifacts change.
- Do not duplicate long-form content across wiki and `docs/`; prefer one canonical artifact plus cross-links.

## Change Routing (What to Update When)

| Change type | Required updates |
| --- | --- |
| Public Rust API behavior/signatures | `rustdoc` comments + impacted wiki pages + doctests |
| UI/runtime workflow or user-facing behavior | wiki tutorials/how-to/explanations + relevant `rustdoc` |
| Architecture or boundary changes | ADR (`docs/adr/*`) + wiki explanations + wiki ADR register |
| Operational procedure or governance changes | SOP/reference docs under `docs/` + wiki runbook/reference pages |
| New design artifact (diagram/spec) | source under `docs/assets/*` or `docs/reference/openapi/*` + wiki artifact registry |

## Diataxis Placement Rules

Use this decision order before creating a page:

1. Is the reader learning for the first time? -> `Tutorials`
2. Is the reader trying to finish a specific task? -> `How-To Guides`
3. Is the reader asking why the system is designed this way? -> `Explanations`
4. Is the reader looking for exact facts, commands, structures, or artifact indexes? -> `Reference`

If a page mixes multiple intents, split it.

## Wiki Submodule Workflow (Required)

The wiki is version-controlled as the `wiki/` git submodule and must be reviewed with code changes.

### Before editing

```bash
git submodule sync --recursive
git submodule update --init --recursive
git -C wiki status --short
git -C wiki fetch origin
```

If `wiki/` is on a local branch, fast-forward it:

```bash
git -C wiki pull --ff-only
```

If `wiki/` is detached, create/switch to a local branch tracking the wiki default branch before committing.

## Commit and PR Workflow for Wiki Changes

1. Commit wiki page edits inside `wiki/`.
2. Return to the main repository and stage `wiki/` (submodule pointer).
3. Include the pointer update in the same PR as related code/docs changes.
4. Run validation commands before requesting review.

## Required Validation (Typical)

```bash
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

Use targeted how-to pages for additional checks:

- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

## Review Expectations

Reviewers should verify:

- page category placement is correct (tutorial/how-to/explanation/reference)
- affected formal artifacts (ADRs, SOPs, diagrams, commands) are updated or explicitly N/A
- wiki links point to the correct canonical artifact pages
- `wiki/` submodule pointer is included when wiki content changed

## Related Pages

- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)
- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
