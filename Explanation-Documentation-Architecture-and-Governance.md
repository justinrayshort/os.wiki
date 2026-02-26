# Explanation: Documentation Architecture and Governance

This page explains why the project uses a split documentation system while still treating the wiki as the canonical knowledge hub.

## Why the Wiki Is the Primary Knowledge Hub

Readers need one stable entry point. The wiki provides:

- persistent human-readable navigation
- cross-linking across tutorials, how-to guides, explanations, and reference indexes
- version-controlled history through the `wiki/` submodule
- review visibility in the same PRs as code changes

Without a hub, knowledge fragments across README files, source comments, and governance docs.

## Why the System Is Split Instead of Duplicated

Different documentation artifacts have different technical constraints:

- `rustdoc` is best for API signatures, item docs, and doctestable examples because it is generated from code comments.
- `docs/` is best for ADRs, SOPs, and contract-validated documents because `cargo xtask docs` enforces metadata and structure.
- The wiki is best for reader-oriented navigation and Diataxis content organization.

The project therefore uses a **hub-and-artifact** model:

- canonical artifact lives where tooling can validate it best
- wiki indexes, explains, and cross-links all artifacts
- duplication is minimized to avoid drift

## Why Diataxis Is Enforced

Diataxis prevents category drift and improves maintenance quality.

Examples of drift this avoids:

- tutorials turning into command references
- how-to guides accumulating architecture history
- explanations becoming operational runbooks
- reference pages accumulating opinions and advice

Strict category separation also makes reviews easier: reviewers can evaluate intent fit as well as accuracy.

## Why ADRs and SOPs Stay in `docs/`

ADRs and SOPs are formal governance artifacts that benefit from machine validation (frontmatter contracts, heading checks, freshness audits, artifact reporting). The wiki exposes them via structured registries so they remain easy to discover and navigate.

See:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

## Why the Wiki Is Tracked as a Git Submodule

GitHub wikis are separate repositories. Tracking the wiki as `wiki/` in the main repository enables:

- local editing and validation
- PR review of documentation changes alongside code changes
- explicit pointer updates when wiki content changes
- reproducible documentation state for contributors

## Consequence for Contributors

A documentation change is not complete until the correct artifact and the corresponding wiki index/navigation pages are both accurate.

Use [Contributing Standards](Contributing-to-Docs) and [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request) for the operational workflow.
