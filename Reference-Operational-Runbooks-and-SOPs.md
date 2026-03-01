# Reference: Operational Runbooks and SOPs

This page is the operational-procedure registry for the project. Formal SOP source files are stored in `docs/sop/` and indexed here so contributors can find them from the wiki hub.

## Canonical Source

- Directory (repo): [`docs/sop/`](https://github.com/justinrayshort/os/tree/main/docs/sop)
- SOP template: [`docs/sop/sop-template.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/sop-template.md)

## Current Formal Procedures (SOP)

| Procedure | Purpose | Owner (from frontmatter) | Canonical source |
| --- | --- | --- | --- |
| SOP: Documentation System Operation and Governance | Authoring, validating, reviewing, and auditing docs across rustdoc/wiki/`docs` surfaces | `architecture-owner` | [`docs/sop/documentation-system-sop.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/documentation-system-sop.md) |
| SOP: Quarterly Documentation Audit | Quarterly audit workflow and artifact generation (`.artifacts/docs-audit.json`) | `platform-team` | [`docs/sop/quarterly-documentation-audit.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/quarterly-documentation-audit.md) |
| SOP: Performance Engineering and Regression Validation | Repeatable profiling/benchmarking workflow with correctness validation and regression comparison | `platform-team` | [`docs/sop/performance-engineering-sop.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/performance-engineering-sop.md) |
| SOP: UI Design Conformance Review (Apple HIG + Neumorphic Shell) | Repeatable review, evidence collection, and change-control for shell UI conformance work | `platform-team` | [`docs/sop/ui-design-conformance-review-sop.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/ui-design-conformance-review-sop.md) |
| SOP Template | Required structure for future SOPs | `architecture-owner` | [`docs/sop/sop-template.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/sop-template.md) |

## Operational Reference (Non-SOP but Used During Development)

Shared UI governance references:

- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
- [Reference: System Architecture Map](Reference-System-Architecture-Map)

These wiki/how-to pages are practical runbooks for day-to-day engineering work:

- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

## Procedure Placement Rule

- Use `docs/sop/*` for formal controlled procedures with version history and contract validation.
- Use wiki how-to guides for practical task execution guidance.
- Cross-link both when a how-to depends on a formal SOP.

## Gaps / Future Operational Runbooks

As the project moves beyond prototype stage, add formal runbooks (and index them here) for topics such as:

- production deployment/release operations (if introduced)
- incident response and rollback workflows
- browser compatibility certification matrix execution
- storage migration rollout and recovery steps
- controlled benchmark environment operation and artifact publishing (if/when introduced)
