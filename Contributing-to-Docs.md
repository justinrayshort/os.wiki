# Contributing Standards (Code + Docs + Wiki)

This page defines how contributors keep implementation and documentation aligned. The goal is not just to "update docs," but to preserve a coherent Diataxis-based knowledge system that matches the current code, architecture, and operational workflows.

## First Principle: Documentation Is Part of the Change

When behavior, APIs, architecture, or contributor workflow changes, the documentation update belongs in the same review workflow.

Do not treat the wiki, `rustdoc`, and `docs/` artifacts as optional follow-up work.

## What the Documentation System Is (and Why It Is Split)

Use the project's documentation surfaces by intent:

- `wiki/` -> canonical navigation + Diataxis content (tutorials, how-to guides, explanations, reference indexes)
- `rustdoc` -> authoritative code-level API reference generated from Rust source comments
- `docs/` -> canonical ADRs, SOPs, and formal reference/governance artifacts with validation contracts

The wiki is the contributor-facing hub, but it is not the canonical storage location for every artifact type.

## Required Change Routing (What to Update When)

| Change type | Required documentation updates |
| --- | --- |
| Public Rust API behavior/signatures | `rustdoc` comments (`//!` / `///`) + impacted wiki pages + doctests (when applicable) |
| Runtime behavior or user/developer workflow | wiki tutorial/how-to/explanation pages + relevant `rustdoc` if API semantics changed |
| Architecture or system boundaries | ADR in `docs/adr/*` (when decision-level) + wiki explanations + affected reference pages |
| Operational procedures / governance | `docs/sop/*` or `docs/reference/*` + corresponding wiki reference/how-to pages |
| New diagrams/specs/assets | canonical artifact in `docs/assets/*` / `docs/reference/openapi/*` + relevant wiki registry/index page |

## Diataxis Placement Rules (Strict)

Decide page placement in this order before creating or expanding a page:

1. First-time learning outcome -> [Tutorials](Tutorials)
2. Specific task completion -> [How-To Guides](How-To-Guides)
3. Architectural rationale / tradeoffs -> [Explanations](Explanations)
4. Exact facts / commands / maps / registries -> [Reference](API-Reference-(rustdoc))

If content mixes intents, split it. Do not solve category drift by adding headings to a mixed page.

## Instructional Page Template Enforcement (Tutorials + How-To Guides)

Tutorial pages (`wiki/Tutorial-*.md`) and how-to pages (`wiki/How-to-*.md`) must use the shared instructional template headings in this order:

- `## Outcome`
- `## Entry Criteria`
- `### Prior Knowledge`
- `### Environment Setup`
- `### Dependencies`
- `## Procedure`
- `## Validation`
- `## Next Steps`

`cargo xtask docs wiki` enforces the level-2 section sequence and the `Entry Criteria` level-3 subsection sequence to prevent structural drift.

## Contributor Reading Path (Recommended Before Major Changes)

For new contributors, the fastest reliable onboarding sequence is:

1. [Tutorials](Tutorials)
2. [Explanations](Explanations) (read in order)
3. [How-to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
4. [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

This reduces incorrect edits caused by missing architectural or governance context.

## Wiki Submodule Workflow (Required)

The wiki is version-controlled as the `wiki/` submodule and must be updated/reviewed alongside code and repo docs changes.

### Before editing wiki pages

```bash
cargo wiki status
git -C wiki fetch origin
```

If the submodule is missing locally and you are not already carrying in-progress wiki edits, initialize or refresh it with:

```bash
cargo wiki sync
```

If the wiki checkout is on a local branch, fast-forward it:

```bash
git -C wiki pull --ff-only
```

If detached, switch/create a local tracking branch before committing.

## Commit and PR Workflow (When Wiki Content Changes)

1. Commit wiki page changes inside `wiki/`.
2. Return to the main repo and stage `wiki/` (submodule pointer).
3. Include the pointer update in the same PR as related code/docs changes.
4. Run validation before requesting review.
5. Record the affected rustdoc/wiki/docs surfaces and the validation commands run in the PR description or review notes.

## Validation Requirements (Typical)

Minimum documentation validation for wiki/doc changes:

```bash
cargo xtask docs wiki
cargo xtask docs all
```

When `rustdoc` changed:

```bash
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

Use [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks) for change-scope-specific verification combinations.

## Review Expectations

Reviewers should verify:

- correct Diataxis placement (tutorial/how-to/explanation/reference)
- synchronization between code changes and required docs surfaces
- updated wiki indexes/registries when formal artifacts changed
- correct canonical artifact links (no duplicated "shadow" docs)
- `wiki/` submodule pointer included when wiki content changed

## Related Pages

- [Home](Home)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)
