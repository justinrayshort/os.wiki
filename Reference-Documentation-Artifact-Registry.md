# Reference: Documentation Artifact Registry

This page is the complete inventory and navigation registry for formal documentation artifacts across the project.

It is the wiki-level index that ties together `rustdoc`, wiki Diataxis pages, and repo-native governance artifacts.

## 1. Wiki Diataxis Content (Canonical Navigation Layer)

### Tutorials

- [Tutorials](Tutorials)
- [Tutorial: Run the Prototype Locally](Tutorial-Run-the-Prototype-Locally)
- [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)
- [Tutorial: First Documentation Change](Tutorial-First-Documentation-Change)

### How-to Guides

- [How-To Guides](How-To-Guides)
- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App)
- [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

### Explanations

- [Explanations](Explanations)
- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
- [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)

### Reference

- [Reference (API + Architecture + Operations)](API-Reference-(rustdoc))
- [Reference: System Architecture Map](Reference-System-Architecture-Map)
- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)

## 2. Rust API Reference (`rustdoc`)

Authoritative API docs are generated from Rust code comments.

Primary entrypoint:

- `cargo doc --workspace --no-deps` -> local `target/doc/index.html`

Primary crates:

- `site`
- `desktop_runtime`
- `platform_host`
- `platform_storage`
- `xtask` (tooling behavior reference)

## 3. Formal Decisions (Repo ADRs)

Canonical directory:

- [`docs/adr/`](https://github.com/justinrayshort/os/tree/main/docs/adr)

Indexed in wiki:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)

## 4. Formal Operational Procedures (Repo SOPs)

Canonical directory:

- [`docs/sop/`](https://github.com/justinrayshort/os/tree/main/docs/sop)

Indexed in wiki:

- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- includes the UI design conformance review SOP (Apple HIG + Fluent integration)

## 5. Repo-Native Reference and Governance Docs

Canonical directory:

- [`docs/reference/`](https://github.com/justinrayshort/os/tree/main/docs/reference)

Notable references:

- desktop shell HIG + Fluent conformance checklist
- documentation contracts
- ownership/lifecycle states
- toolchain and validation pipeline
- command entry points
- performance engineering and benchmarking strategy
- documentation strategy and metrics
- OpenAPI assets (`docs/reference/openapi/`)

Related wiki indexes:

- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)

## 6. Diagram and Design Assets

Canonical directory:

- [`docs/assets/`](https://github.com/justinrayshort/os/tree/main/docs/assets)

Wiki-rendered architecture diagrams:

- [Reference: System Diagrams](Reference-System-Diagrams)

## 7. Maintenance Requirements for This Registry

Update this page when any of the following happens:

- a wiki page is added/removed/renamed
- a new ADR or SOP is added
- a new formal artifact directory is introduced
- canonical documentation storage rules change

This page should remain complete and neutral; it is not a tutorial or policy page.
