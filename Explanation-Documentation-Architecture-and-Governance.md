# Explanation: Documentation Architecture and Governance

This page is the final step in the explanation sequence. It explains why the project treats documentation as a governed engineering system and how the wiki, `rustdoc`, and repo-native docs cooperate without duplicating ownership.

## Why Documentation Is an Architectural Concern Here

The project combines runtime behavior, browser constraints, persistence compatibility, performance workflows, and contributor tooling. Those concerns evolve together.

Without a governed documentation system, knowledge fragments quickly across source comments, wiki pages, ADRs, SOPs, and review discussions. Contributors then make changes with incomplete context.

The documentation architecture exists to keep the contributor mental model synchronized with implementation and governance artifacts.

## The Hub-and-Artifact Model (Why the System Is Split)

The project uses a deliberate split:

- **Wiki (`wiki/`)** -> canonical navigation and Diataxis content (tutorials, how-to guides, explanations, reference indexes)
- **`rustdoc`** -> authoritative code-level API reference generated from Rust source comments
- **`docs/`** -> canonical formal artifacts (ADRs, SOPs, validated reference/governance docs, diagrams/assets)

This is not duplication. It is specialization by artifact type and tooling requirement.

## Why the Wiki Is the Canonical Knowledge Hub

The wiki is the contributor-facing entry point because it provides:

- a progressive narrative for onboarding and architecture understanding
- stable category-based navigation (Diataxis)
- cross-links across tutorials, procedures, rationale, and reference registries
- reviewable version history through the `wiki/` submodule workflow

It gives contributors one place to start while still pointing them to the correct canonical artifact for exact details.

## Why Diataxis Is Enforced Strictly

Diataxis is used as a maintenance discipline, not just an organizational label.

Strict separation prevents predictable failure modes:

- tutorials turning into policy or command dumps
- how-to guides accumulating architecture history
- explanations becoming runbooks
- reference pages filling up with advice and opinion

The result is a documentation system that matches reader intent and stays reviewable as the project grows.

## Why ADRs, SOPs, and Formal References Stay in `docs/`

ADRs, SOPs, and formal reference artifacts benefit from machine validation and structured governance:

- frontmatter/schema checks
- SOP heading validation
- freshness/audit reporting
- artifact registries and consistency checks (`cargo xtask docs ...`)

Keeping them in `docs/` preserves those guarantees while the wiki provides discoverability and context.

## Why the Wiki Is a Git Submodule

GitHub wikis are separate repositories. Tracking the wiki as `wiki/` inside the main repo enables contributors to:

- edit and review wiki content alongside code changes
- validate navigation/link expectations locally
- include explicit submodule pointer updates in the same PR when behavior/docs change together

This turns wiki maintenance into a normal reviewable engineering workflow.

## Consequence for Contributors

A change is not complete when code compiles. It is complete when the documentation system still reflects reality across the correct surfaces:

- `rustdoc` for API semantics
- wiki pages for reader-facing navigation, tasks, and rationale
- `docs/` artifacts for ADR/SOP/reference governance

This is why documentation updates are required in the same review workflow as material code, architecture, or process changes.

## From Rationale to Action

Use these pages to apply the governance model:

- [Contributing Standards (Code + Docs + Wiki)](Contributing-to-Docs)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)
