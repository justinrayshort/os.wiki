# Explanation: Browser Host Boundary and Storage Model

This page explains how the project maps OS-like behavior onto browser APIs and why the codebase is moving toward a typed host abstraction.

## Problem the Architecture Solves

The application wants desktop-like behavior (windows, persistence, file browsing, app state) but runs inside a browser sandbox. Browser APIs are asynchronous, permission-gated, and vary by capability.

If browser calls are scattered across UI components and apps, the system becomes hard to reason about and hard to evolve.

## Current Practical Boundary (Today)

The boundary is partially established:

- `desktop_runtime` models state and emits side-effect intents (`RuntimeEffect`)
- `platform_storage` provides browser-facing helpers for app-state, cache, explorer filesystem, and local prefs
- `platform_host` now captures typed host contracts/models to support a cleaner long-term boundary

This is a transition state, not the final end-state.

## Persistence Model (Current)

### Durable app and desktop state

`platform_storage` uses versioned `AppStateEnvelope` payloads (from `platform_host`) for durable app/desktop state.

Key properties:

- envelope version field (`APP_STATE_ENVELOPE_VERSION`)
- per-domain namespace strings (`system.desktop`, `app.notepad`, etc.)
- schema version per payload
- monotonic timestamp (`updated_at_unix_ms`)

### Lightweight compatibility and preference state

Some values still use `localStorage` directly in `desktop_runtime::persistence`:

- theme (`retrodesk.theme.v1`)
- terminal history (`retrodesk.terminal_history.v1`)
- legacy boot snapshot compatibility (`retrodesk.layout.v1`)

This split exists to preserve compatibility while migration work proceeds.

### Explorer-specific persistence and cache

Explorer uses typed models for:

- backend selection (`native-fs-access` vs `indexed-db-virtual`)
- permission state (`granted`, `prompt`, `denied`, `unsupported`, `virtual`)
- preview cache key format (`file-preview:<path>`)

The browser implementation currently lives in `platform_storage` and its WASM bridge.

## Why ADR-0002 Matters

ADR-0002 defines the move to a unified, capability-driven host abstraction:

- `platform_host` -> typed contracts and models (no direct browser API usage in the public API)
- `platform_host_web` (planned) -> browser implementations/adapters
- `platform_storage` -> temporary compatibility facade during migration

This approach avoids a flag-day rewrite and protects stored user data compatibility.

## Compatibility Invariants (Current)

These invariants are explicitly called out in ADR-0002 and should be treated as design constraints during migration:

- IndexedDB database name `retrodesk_os`
- object stores `app_state`, `vfs_nodes`, `fs_config`
- existing namespace strings (for example `system.desktop`, `app.notepad`)
- app-state envelope semantics and versioning behavior
- explorer path normalization and preview cache key format

## Tradeoff Summary

### Benefits

- clearer separation of desktop semantics from browser implementation details
- better testability via typed models and in-memory/no-op services
- safer future integration of more browser capabilities (clipboard, notifications, devices, networking)

### Costs

- temporary duplication during migration
- mixed persistence paths during compatibility phases
- more crates/modules to understand upfront

## Related Pages

- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Reference: System Architecture Map](Reference-System-Architecture-Map)
- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
