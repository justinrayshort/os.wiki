# Reference: Documentation Artifact Registry

This page is the neutral inventory and navigation registry for the project's documentation system. It records where artifacts live and how the wiki's Diataxis pages connect to canonical code- and repo-native documentation sources.

## 1. Wiki Diataxis Content (Canonical Navigation and Narrative Layer)

### Tutorials

- [Tutorials](Tutorials)
- [Tutorial: Run the Prototype Locally](Tutorial-Run-the-Prototype-Locally)
- [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)
- [Tutorial: First Documentation Change](Tutorial-First-Documentation-Change)

### How-To Guides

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
- [Explanation: Technology Choices and Tooling Ecosystem](Explanation-Technology-Choices-and-Tooling-Ecosystem)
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
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

### Contributor / governance entry page

- [Contributing Standards (Code + Docs + Wiki)](Contributing-to-Docs)

## 2. Rust API Reference (`rustdoc`) (Authoritative Code-Level Reference)

Authoritative API docs are generated from Rust source comments.

Primary local entrypoint:

- `cargo doc --workspace --no-deps` -> `target/doc/index.html`
- `cargo test --workspace --doc` -> validates runnable examples and intra-doc expectations

Primary crates commonly used as entry points:

- `site`
- `desktop_runtime`
- `platform_host`
- `platform_host_web`
- `xtask`

## 3. Formal Decisions (ADRs)

Canonical directory:

- [`docs/adr/`](https://github.com/justinrayshort/os/tree/main/docs/adr)

Wiki registry:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)

## 4. Formal Operational Procedures (SOPs / Runbooks)

Canonical directory:

- [`docs/sop/`](https://github.com/justinrayshort/os/tree/main/docs/sop)

Wiki registry:

- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)

## 5. Repo-Native Reference and Governance Artifacts

Canonical directory:

- [`docs/reference/`](https://github.com/justinrayshort/os/tree/main/docs/reference)

Includes (non-exhaustive examples):

- command entry points and verification references
- performance engineering and benchmarking guidance
- documentation strategy/contracts/metrics
- system architecture assessment and target-state guidance
- unified window manager and app runtime contract reference
- UI design-system and HIG conformance materials
- OpenAPI assets under `docs/reference/openapi/`

Related wiki indexes:

- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
- [Reference: System Architecture Map](Reference-System-Architecture-Map)

Notable architecture reference artifact:

- [`docs/reference/system-architecture-assessment-and-target-state.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/system-architecture-assessment-and-target-state.md)

## 6. Diagram and Design Assets

Canonical directories:

- [`docs/assets/`](https://github.com/justinrayshort/os/tree/main/docs/assets)
- [`docs/reference/openapi/`](https://github.com/justinrayshort/os/tree/main/docs/reference/openapi)

Wiki access pages:

- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)

## 7. Registry Maintenance Rules

Update this registry when any of the following changes:

- a wiki page is added, removed, or renamed
- a new ADR, SOP, or formal reference artifact class is introduced
- canonical storage rules change
- Cargo-managed contributor workflow entrypoints change (`cargo wiki`, `cargo xtask docs`, `cargo verify`, `cargo e2e`, `cargo perf`)
- major contributor navigation pages are reorganized

This page is a reference inventory. Keep it complete and neutral (not tutorial, how-to, or explanation content).
