# OS Project Documentation Hub

This wiki is the canonical knowledge hub for the `os` project: a browser-hosted retro desktop prototype built with Rust, Leptos, and WASM.

It is organized using **Diataxis** and acts as the primary navigation layer for all formal documentation artifacts, including:

- Tutorials (guided learning)
- How-to guides (task completion)
- Explanations (design rationale)
- Reference material (API, architecture maps, ADR/SOP registries, diagrams, commands)

Some formal artifacts are intentionally stored outside the wiki for technical reasons:

- `rustdoc` remains the authoritative API reference generated from Rust source comments.
- `docs/` remains the machine-validated source for ADRs, SOPs, contracts, and supporting assets.

This wiki indexes and cross-links those artifacts so the full documentation system is discoverable from one place without duplicating maintenance surfaces.

## System Overview

The project implements a desktop-like shell in the browser with window management, deep-link bootstrapping, and persistence-backed mini-apps.

Current major workspace components:

- `crates/site`: Leptos web entrypoints, routing, and URL deep-link parsing
- `crates/desktop_runtime`: desktop state model, reducer, shell UI components, persistence hooks
- `crates/platform_host`: typed host contracts/models for storage, cache, explorer/fs, prefs, session, time
- `crates/platform_storage`: browser storage/cache/explorer implementation and compatibility facade
- `crates/apps/*`: mounted desktop apps (`calculator`, `explorer`, `notepad`, `terminal`) plus placeholders managed by runtime
- `xtask`: local developer workflow orchestration and docs validation (`cargo xtask ...`)

## Start Here (By Goal)

### Learn the system

- [Tutorials](Tutorials)
- [Tutorial: Run the Prototype Locally](Tutorial-Run-the-Prototype-Locally)
- [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)

### Perform a specific task

- [How-To Guides](How-To-Guides)
- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

### Understand architecture and rationale

- [Explanations](Explanations)
- [System Architecture Overview](Explanation-System-Architecture-Overview)
- [Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- [Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
- [Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)

### Find canonical references and formal artifacts

- [Reference (API + Architecture + Operations)](API-Reference-(rustdoc))
- [System Architecture Map](Reference-System-Architecture-Map)
- [System Diagrams](Reference-System-Diagrams)
- [Architecture Decision Records (ADR) Register](Reference-Architecture-Decision-Records)
- [Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- [Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- [Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

## Diataxis Classification (Strict Separation)

| Category | Purpose | What belongs here | What does not belong here |
| --- | --- | --- | --- |
| Tutorials | Guided learning for first-time outcomes | Linear, finishable walkthroughs | Exhaustive command matrices, policy rules |
| How-to Guides | Practical task completion | Procedures, checks, recovery steps | Broad rationale or historical context |
| Explanations | Rationale and mental models | Tradeoffs, constraints, design intent | Step-by-step operational checklists |
| Reference | Neutral, complete facts | APIs, architecture maps, ADR/SOP registers, commands, schemas | Opinionated guidance or learning sequences |

## Formal Artifact Access Model

The wiki is the definitive **access point** for the documentation system. Canonical artifact storage is split to match tooling and validation needs:

- API details: `rustdoc` (generated from `///` and `//!` comments)
- Formal decisions and procedures: repo-native `docs/adr/*` and `docs/sop/*`
- Design/support assets: `docs/assets/*`, `docs/reference/openapi/*`
- Reader navigation and cross-linking: this GitHub Wiki (`wiki/` submodule)

Use [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry) for a complete inventory.

## Contribution and Maintenance

Use [Contributing Standards](Contributing-to-Docs) before editing the wiki or formal documentation artifacts. That page covers:

- Diataxis page placement rules
- Wiki submodule workflow (`wiki/` commit + submodule pointer update)
- Documentation update requirements in code PRs
- Validation commands and review expectations
