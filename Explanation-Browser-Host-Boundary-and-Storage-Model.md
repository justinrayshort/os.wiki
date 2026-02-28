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

The codebase now uses a contract-first host boundary with runtime wiring layered on top of it.

### Runtime side (`desktop_runtime`)

The runtime owns state and emits effect intents (`RuntimeEffect`). It should describe *what* needs to happen (persist layout, save theme, apply deep link), not *how* the browser performs it.

### Contract/model side (`platform_host`)

`platform_host` defines typed models and contracts for host domains such as:

- app-state storage envelopes and namespaces
- preferences storage conventions
- explorer/backend capability and permission models
- wallpaper configuration, library, and source-resolution models
- filesystem/domain types used across runtime and storage layers

This crate captures the interface the runtime wants, without requiring direct browser API references in the model layer.

### Browser implementation side (`platform_host_web`)

`platform_host_web` provides the concrete browser-side implementations and adapter factories for:

- IndexedDB-backed durable app state
- preference storage
- content caching
- explorer/filesystem bridging
- notification and wallpaper-library services

It exposes compile-time host-strategy selection and builds the concrete adapter bundles used by
runtime wiring. Those adapters are now injected into apps through `desktop_app_contract::AppServices`
host-service wrappers and into runtime internals through `desktop_runtime::host::DesktopHostContext`
rather than being imported directly across app/runtime modules. At the
runtime/app boundary, typed hydrate calls are expected to route through
`load_app_state_with_migration(...)` so legacy-schema handling remains explicit per namespace and
direct envelope-load usage does not leak back into app/runtime layers.

### Native desktop implementation side (`desktop_tauri`)

`desktop_tauri` owns the native desktop bootstrap and transport commands that satisfy the same
`platform_host` contract surface. App-state, prefs, cache, and explorer operations route through
Tauri commands when the desktop build enables the desktop host path.

Explorer operations are also routed through Tauri command transport in desktop mode
(`explorer_status`, `explorer_list_dir`, `explorer_read_text_file`, `explorer_write_text_file`,
`explorer_create_dir`, `explorer_create_file`, `explorer_delete`, `explorer_stat`) with scoped-root
enforcement on native paths.

On the browser implementation side, `platform_host_web` routes bridge calls through domain modules
(`bridge/app_state`, `bridge/cache`, `bridge/fs`) over shared interop glue so host domains can
evolve independently without changing caller-facing contracts.

## Persistence Model (Why It Is Split Today)

The persistence model still carries some compatibility behavior, but it now hangs off the typed host
contracts rather than a separate storage facade crate.

### Durable app/desktop state

Durable state is stored using versioned envelopes (`AppStateEnvelope`) and stable namespaces. This supports schema evolution and compatibility guarantees across app/runtime changes.

### Lightweight preference/compatibility state

Legacy layout snapshot fallback still reads the historical localStorage snapshot key, but runtime
theme/terminal-history compatibility data and Explorer UI preferences use typed host prefs helpers
instead of direct localStorage writes.

### Explorer-specific state/caches

Explorer behavior depends on backend capability and permission state that are modeled explicitly,
then implemented with browser or desktop filesystem services.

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

This is why contributors should treat compatibility-sensitive storage identifiers as managed
contracts, not as implementation details to "clean up" casually.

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
- external URL opening now follows the same typed host boundary as persistence, explorer, and
  notifications instead of relying on a runtime-side placeholder

### Costs

- temporary duplication and mixed persistence paths
- more concepts/crates for new contributors to learn
- extra documentation discipline to keep boundary behavior clear
- config remains a prefs-backed namespace/key surface even though app-facing reads now flow through
  `AppServices::config` instead of ad hoc host imports

## What Contributors Should Do With This Model

- Use [Reference: System Architecture Map](Reference-System-Architecture-Map) for exact type/module locations.
- Use [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State) for debugging procedures.
- Use [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) before changing storage contracts, host adapter strategy, or desktop capability assumptions.

## Continue the Narrative

Read next: [Explanation: Technology Choices and Tooling Ecosystem](Explanation-Technology-Choices-and-Tooling-Ecosystem)
