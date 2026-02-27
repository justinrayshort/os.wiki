# Explanation: Browser Host Boundary and Storage Model

This page is the second step in the explanation sequence. It explains the most important architectural boundary in the project: how OS-like runtime behavior is mapped onto host capabilities (browser and Tauri-hosted) without leaking environment API details into the desktop semantics layer.

## Why a Host Boundary Is Necessary

The system wants desktop-like behavior (windows, persistence, file browsing, app state), but host environments provide capabilities that are:

- asynchronous
- permission-gated
- sandboxed
- inconsistent across environments/capabilities

If environment-specific APIs are invoked directly throughout shell components and app code, the codebase becomes difficult to test, migrate, and reason about.

The host boundary is the mechanism that keeps desktop semantics separate from capability-specific implementation details.

## The Boundary in Practice (Current Architecture)

The codebase is in an incremental transition, not a completed end-state.

### Runtime side (`desktop_runtime`)

The runtime owns state and emits effect intents (`RuntimeEffect`). It should describe *what* needs to happen (persist layout, save theme, apply deep link), not *how* the browser performs it.

### Contract/model side (`platform_host`)

`platform_host` defines typed models and contracts for host domains such as:

- app-state storage envelopes and namespaces
- preferences storage conventions
- explorer/backend capability and permission models
- filesystem/domain types used across runtime and storage layers

This crate captures the interface the runtime wants, without requiring direct browser API references in the model layer.

### Browser implementation / compatibility side (`platform_storage`)

`platform_storage` currently provides browser-backed helpers and compatibility behavior for:

- IndexedDB-backed durable app state
- localStorage-backed lightweight preferences/history compatibility paths
- explorer cache/filesystem bridging

It is both a production implementation surface and a migration bridge.
It now exposes explicit host-strategy selection (browser adapters by default, desktop strategy
selection behind feature flags) so desktop transport integration can land incrementally without a
flag day.
At the runtime/app boundary, typed hydrate calls are expected to route through
`load_app_state_with_migration(...)` so legacy-schema handling remains explicit per namespace and
direct envelope-load usage does not leak back into app/runtime layers.
Low-level envelope access is now explicitly named as boundary-only compatibility API
(`load_app_state_envelope_low_level(...)`, `save_app_state_envelope_low_level(...)`), while the
legacy alias names remain deprecated for backward compatibility.

In the current Stage 3 slice, app-state, prefs, and cache operations can route through Tauri commands
(`app_state_load`, `app_state_save`, `app_state_delete`, `app_state_namespaces`,
`prefs_load`, `prefs_save`, `prefs_delete`,
`cache_put_text`, `cache_get_text`, `cache_delete`) when the desktop build uses `site` feature
`desktop-tauri` -> `desktop_runtime/desktop-tauri` -> `platform_storage/desktop-host-tauri`.

Explorer operations are also routed through Tauri command transport in desktop mode
(`explorer_status`, `explorer_list_dir`, `explorer_read_text_file`, `explorer_write_text_file`,
`explorer_create_dir`, `explorer_create_file`, `explorer_delete`, `explorer_stat`) with scoped-root
enforcement on native paths.

On the browser implementation side, `platform_host_web` now routes bridge calls through domain
modules (`bridge/app_state`, `bridge/cache`, `bridge/fs`) over shared interop glue so host domains
can evolve independently without changing caller-facing contracts.

## Persistence Model (Why It Is Split Today)

The persistence model is intentionally mixed while migration work proceeds.

### Durable app/desktop state

Durable state is stored using versioned envelopes (`AppStateEnvelope`) and stable namespaces. This supports schema evolution and compatibility guarantees across app/runtime changes.

### Lightweight preference/compatibility state

Legacy layout snapshot fallback still reads the historical localStorage snapshot key, but runtime
theme/terminal-history compatibility data and Explorer UI preferences now use typed host prefs
helpers instead of direct localStorage writes.

### Explorer-specific state/caches

Explorer behavior depends on backend capability and permission state that are modeled explicitly, then implemented with browser storage/filesystem bridges.

The split is not accidental; it is a compatibility and migration strategy.

## Why ADR-0002 and ADR-0003 Are Structurally Important

ADR-0002 defines the direction toward a capability-driven host abstraction and documents the migration constraints. In practice, it enables the project to:

- improve boundary clarity without rewriting everything at once
- preserve stored user data compatibility
- move browser-specific behavior behind typed interfaces gradually

ADR-0003 extends this boundary strategy to desktop distribution by defining a staged migration to a
Tauri v2 command-based host architecture while preserving shared runtime and app crates.

Together they define:

- the contract-first boundary strategy (`platform_host` as the typed source of truth)
- the browser implementation and compatibility constraints (ADR-0002)
- the desktop migration plan, IPC boundary, and security/capability hardening requirements (ADR-0003)

This is why contributors should treat the current mixed state as a managed transition, not a design inconsistency to "clean up" casually.

## Compatibility Invariants (Design Constraints, Not Suggestions)

During migration, certain identifiers and storage semantics are compatibility contracts:

- IndexedDB database name (`retrodesk_os`)
- object store names (`app_state`, `vfs_nodes`, `fs_config`)
- stable app-state namespaces (for example `system.desktop`, `app.notepad`)
- app-state envelope semantics/versioning behavior
- explorer path normalization and preview cache key formats

Changes to these require explicit architectural review and likely ADR/docs updates.

## Tradeoffs of the Current Approach

### Benefits

- runtime logic stays focused on desktop semantics
- typed models improve testability and portability
- migration can proceed incrementally while preserving data compatibility

### Costs

- temporary duplication and mixed persistence paths
- more concepts/crates for new contributors to learn
- extra documentation discipline to keep boundary behavior clear

## What Contributors Should Do With This Model

- Use [Reference: System Architecture Map](Reference-System-Architecture-Map) for exact type/module locations.
- Use [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State) for debugging procedures.
- Use [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) before changing storage contracts, host adapter strategy, or desktop capability assumptions.

## Continue the Narrative

Read next: [Explanation: Technology Choices and Tooling Ecosystem](Explanation-Technology-Choices-and-Tooling-Ecosystem)
