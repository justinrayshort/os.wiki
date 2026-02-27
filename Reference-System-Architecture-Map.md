# Reference: System Architecture Map

This page is a neutral, architecture-aligned map of the current project structure and key runtime/storage contracts.

## Workspace Crates (Current)

| Crate | Role | Primary responsibilities | Key docs path |
| --- | --- | --- | --- |
| `site` | web entry | Leptos app root, routes, deep-link parsing, browser mount | `crates/site/src/web_app.rs` |
| `desktop_runtime` | shell runtime | state model, reducer/effects, app registry, shell UI, persistence hooks | `crates/desktop_runtime/src/` |
| `platform_host` | host contracts | typed storage/cache/fs/session/time contracts and models | `crates/platform_host/src/` |
| `platform_storage` | compatibility facade | typed adapter selection + browser-host helpers for IndexedDB/cache/localStorage/Explorer | `crates/platform_storage/src/` |
| `crates/apps/calculator` | app UI | calculator UI and persistence integration | `crates/apps/calculator/src/lib.rs` |
| `crates/apps/explorer` | app UI | explorer UI backed by platform storage | `crates/apps/explorer/src/lib.rs` |
| `crates/apps/notepad` | app UI | note editing and persisted workspace | `crates/apps/notepad/src/lib.rs` |
| `crates/apps/terminal` | app UI | terminal UI and transcript persistence | `crates/apps/terminal/src/lib.rs` |
| `xtask` | tooling | docs validation, verification workflows, dev-server orchestration | `xtask/src/` |

## Planned Migration Track (ADR-0003)

The current architecture map above remains accurate for the browser-hosted implementation.
ADR-0003 adds a staged migration track for desktop distribution via Tauri v2 while preserving the
shared runtime/app crates.

Planned architectural additions:

- Tauri application crate/configuration for desktop packaging and command registration
- Tauri-native host implementation layer for app-state, prefs, cache, and explorer filesystem domains
- staged adapter selection in `platform_storage` so browser and desktop host paths remain explicit

Current migration note:

- `platform_storage` now includes explicit host-strategy selection (`browser` default, `desktop stub` feature) while desktop transport wiring is still in progress.

Governance reference:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) (see ADR-0003)

## Runtime Control Flow (Current)

1. `site` parses URL/deep-link input and dispatches runtime actions.
2. `desktop_runtime::reduce_desktop(...)` applies state transitions and returns `RuntimeEffect` intents.
3. shell components/effect execution code perform side effects (persistence, focus, deep-link opening, external URLs, sounds).
4. persistence helpers call `platform_storage` (and some localStorage compatibility paths).
5. browser storage/cache/filesystem APIs are accessed through `platform_storage` and typed models from `platform_host`.

## Key Runtime Types and Boundaries

### `desktop_runtime` core

- `DesktopState` -> authoritative shell state snapshot source
- `DesktopAction` -> user/system intent applied by reducer
- `RuntimeEffect` -> side-effect intents emitted by reducer
- `DeepLinkState` / `DeepLinkOpenTarget` -> parsed URL open targets
- `AppId` -> stable runtime application identifier

### `platform_host` app-state contracts

- `AppStateEnvelope` -> versioned payload wrapper
- `APP_STATE_ENVELOPE_VERSION` -> envelope metadata version
- `AppStateStore` -> async load/save/delete/list contract
- `PrefsStore` -> lightweight key/value JSON preference contract
- `Explorer*` types -> explorer backend/capability/permission/file metadata contracts

## Persistence and Storage Contracts (Current)

### Stable app-state namespaces

Defined in `platform_host::storage::app_state`:

- `system.desktop`
- `app.calculator`
- `app.notepad`
- `app.explorer`
- `app.terminal`
- `app.paint`

### Storage compatibility invariants (active migration constraint)

- IndexedDB database: `retrodesk_os`
- object stores: `app_state`, `vfs_nodes`, `fs_config`
- preserve envelope shape and namespace semantics during host-boundary migration
- app/runtime hydration should use typed helpers with explicit migration hooks (`load_app_state_with_migration(...)`), not direct envelope-load calls

See [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) and [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model).

## App Integration Points

To add a new desktop app, changes typically touch:

- root `Cargo.toml` (workspace member)
- `crates/desktop_runtime/Cargo.toml` (dependency/features)
- `crates/desktop_runtime/src/model.rs` (`AppId`, titles, icons)
- `crates/desktop_runtime/src/apps.rs` (registry + render switch)
- `crates/site/src/web_app.rs` (deep-link aliases, optional)

See [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App).

## Formal Architecture Artifacts

- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Architecture Decision Records (ADR)](Reference-Architecture-Decision-Records)
