# Explanation: Documentation Architecture and Governance

## Why Diataxis Is Enforced

Diataxis prevents category drift. Without hard boundaries, reference pages become tutorials, SOPs become explanations, and operational reliability degrades because readers cannot tell whether a page is normative or informative.

## Why Documentation-as-Code Is Enforced

Documentation failures are production failures when they cause incorrect operations, invalid assumptions, or delayed recovery. Co-locating documentation with code ensures behavioral changes and knowledge changes travel together in review.

## Why Frontmatter Contracts Exist in `docs/`

Ownership, lifecycle status, and invariants are governance signals. They enable automated freshness checks, review routing, and long-horizon maintainability for the repo-native governance corpus.

## Why the `rustdoc` + Wiki Split Exists

Different documentation intents age at different rates:

- API signatures and type contracts change with code and should be generated directly from code comments (`rustdoc`).
- Tutorials/how-to/explanations need reader-centric navigation and lightweight editing in the GitHub Wiki.
- Governance and operational controls (contracts, SOPs, ADRs, validation design) belong in the main repo and remain machine-validated via `cargo xtask docs`.

This split reduces duplication while preserving reviewability.

## Why the Wiki Is Versioned as a Submodule

The wiki is a separate Git repository, but documentation still needs to be reviewed with code changes. Tracking it as the `wiki/` submodule keeps wiki content visible in local workflows, allows validation of required pages/navigation, and makes wiki pointer updates explicit in pull requests.

## Failure Modes This System Addresses

- Orphaned procedures with no owner
- Stale recovery docs that still pass manual review
- Mixed-intent pages (tutorial + reference + explanation in one file)
- Drift between hand-written API reference and real code
- Wiki pages that describe workflows but are not reviewed with code changes
- Broken internal links after refactors
- Diagram drift when screenshots replace source diagrams

## Evolution Strategy

- Expand generated references as the codebase grows (`rustdoc`, OpenAPI, CLI help, schema exports).
- Expand ownership vocabulary and CODEOWNERS mapping when teams formalize.
- Feed audit reports into dashboards for trend analysis.
- Add additional wiki structure checks as new documentation categories/pages become required.
