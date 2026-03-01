# Explanation: Technology Choices and Tooling Ecosystem

This page is the third step in the explanation sequence. It explains why the project uses its current technology stack and why contributor workflows are standardized through Rust-native tooling instead of ad hoc scripts.

## What the Technology Choices Need to Support

The project is not only a UI demo. It needs to support:

- a stateful desktop-like interaction model across browser/WASM and Tauri-hosted environments
- shared domain models across runtime, apps, and platform boundaries
- maintainable evolution of persistence and capability abstractions
- disciplined local verification, documentation governance, and performance work

The stack and tooling choices were made to support those goals as one system.

## Why Rust + WASM (+ Tauri Host) for the Core System

Rust is used for the core runtime, platform models, and app logic because it provides:

- strong typing for shared runtime/storage/domain contracts
- explicit modeling of state transitions and invariants
- refactorability across a multi-crate architecture
- reusable code across runtime, apps, and tooling (`xtask`)

WASM enables that Rust core to run in the browser, while Tauri hosting reuses the same runtime/app crates for desktop distribution. Both paths keep the architecture centered on typed Rust models rather than split-language reimplementations.

Tradeoff:

- browser integration and debugging can be more complex than pure JavaScript/TypeScript stacks, so the project invests more in docs, reference pages, and standardized commands.

## Why Leptos for UI Composition

Leptos provides the web UI/runtime integration layer while allowing the project to keep application behavior and shell state management in Rust.

This is valuable because the project's complexity is not just visual layout. It includes:

- reducer-driven shell behavior
- runtime effect execution
- app integration and launch parameter flow
- storage/persistence boundaries

A Rust-native UI integration path reduces context switching and helps the architecture remain consistent from routing through runtime to platform contracts.

## Why a Multi-Crate Workspace

The workspace is split because the project has distinct responsibilities that benefit from explicit boundaries:

- `site` -> web entry/routing and URL integration
- `desktop_app_contract` -> typed app/runtime integration boundary
- `desktop_runtime` -> shell behavior, reducer, effect model, app orchestration
- `platform_host` -> typed host contracts/models
- `platform_host_web` and `desktop_tauri` -> browser and desktop host implementations
- `crates/apps/*` -> app-specific UI and behavior
- `xtask` -> contributor tooling and validation workflows

This separation makes architecture visible in code structure and supports targeted testing, documentation, and future migration work.

Tradeoff:

- there is more navigation overhead for new contributors, which is why the wiki emphasizes a progressive narrative and architecture map references.

## Why `xtask` and Cargo Aliases Are First-Class Tooling

Contributor workflows are standardized through `xtask` and Cargo aliases because the project has recurring tasks that must stay consistent across contributors:

- docs validation and audit reporting
- performance benchmarking/profiling workflows
- prototype dev-server orchestration
- verification command entry points
- deterministic Playwright UI feedback capture, inspection, and baseline promotion

A Rust-native `xtask` gives the project:

- versioned workflows reviewed in the same repository
- stable command interfaces (`cargo xtask ...`, `cargo perf ...`, `cargo verify ...`)
- one place to evolve defaults without rewriting many scripts/docs

This tooling choice is part of the architecture, not just developer convenience.

The new UI feedback workflow is a concrete example of why the project keeps automation in Rust-backed tooling rather than scattered scripts. `cargo e2e run`, `cargo e2e inspect`, and `cargo e2e promote` now share typed config, deterministic scene seeding, readiness signaling, style/timing artifact capture, failure taxonomy, and schema-versioned manifests, which makes iterative UI work legible to both humans and agents without introducing external CI-specific orchestration.

## Testing Posture in the Tooling Model

The project currently has moderate unit/integration test coverage, concentrated in runtime reducer/effect logic and adapter/boundary behavior. Tooling emphasizes reliable local verification for these critical layers, with broader end-to-end confidence supplemented by docs and operational workflow checks.

## Why the Tooling Ecosystem Includes Documentation Governance

The project treats documentation and validation tooling as part of engineering quality. The tooling ecosystem therefore includes:

- `cargo xtask docs ...` (wiki/doc contract/link/OpenAPI/Mermaid validation)
- `cargo doc` and doctests for `rustdoc`
- reference/checklist/SOP artifacts under `docs/`
- external wiki repository workflow for canonical navigation and explanation pages

This reduces drift between implementation, procedures, and contributor guidance.

## Why Performance Tooling Is Integrated (Not Separate)

Performance engineering is integrated into the same tooling philosophy:

- `cargo perf check`, `cargo perf bench`, baselines, comparisons, profiling wrappers
- artifacts under `.artifacts/perf/`
- documented workflows in reference/how-to pages

The project assumes performance changes require repeatable, reviewable measurements, not local anecdotes.

## Tradeoff Summary

### Benefits

- consistent architecture and contributor experience across code, docs, and tooling
- strong boundaries between runtime semantics and browser/platform details
- repeatable local workflows that support review quality

### Costs

- higher upfront onboarding cost
- more documents and commands to understand
- more discipline required to keep docs and tooling synchronized with code

## Continue the Narrative

Read next: [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)

Then read [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance) to understand how the knowledge system is maintained.
