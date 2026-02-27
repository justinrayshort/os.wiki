# Reference: System Architecture Map

This page is a neutral, architecture-aligned map of the current project structure and key runtime/storage contracts across browser (`wasm32`) and Tauri-hosted execution modes.

## Workspace Crates (Current)

| Crate | Role | Primary responsibilities | Key docs path |
| --- | --- | --- | --- |
| `site` | web entry | Leptos app root, routes, deep-link parsing, browser mount | `crates/site/src/web_app.rs` |
| `desktop_runtime` | shell runtime | state model, reducer/effects, app registry, shell UI, persistence hooks | `crates/desktop_runtime/src/` |
| `desktop_app_contract` | app/runtime contract | typed app mount context, service-injection APIs, lifecycle/events, IPC envelope, suspend policy, registration descriptor | `crates/desktop_app_contract/src/lib.rs` |
| `system_shell_contract` | shell contract | command metadata, shell request/completion/error/event types shared across runtime and terminal UI | `crates/system_shell_contract/src/lib.rs` |
| `shrs_core_headless` | shell parsing | headless argv/token parsing and shell-session evaluation helpers without native TTY bindings | `crates/shrs_core_headless/src/lib.rs` |
| `system_shell` | shell engine | command registry, per-session execution state, dynamic registration, async streaming, cancellation | `crates/system_shell/src/lib.rs` |
| `desktop_tauri` | desktop host shell | Tauri app bootstrap, desktop window/capability configuration, Trunk build handoff for desktop packaging | `crates/desktop_tauri/` |
| `platform_host` | host contracts | typed storage/cache/fs/session/time/wallpaper contracts and models | `crates/platform_host/src/` |
| `platform_host_web` | browser host impl | browser (`wasm32`) implementations of `platform_host` contracts, including wallpaper import/library behavior | `crates/platform_host_web/src/` |
| `platform_storage` | compatibility facade | typed adapter selection + browser-host helpers for IndexedDB/cache/localStorage/Explorer/wallpaper | `crates/platform_storage/src/` |
| `crates/apps/calculator` | app UI | calculator UI and persistence integration | `crates/apps/calculator/src/lib.rs` |
| `crates/apps/explorer` | app UI | explorer UI backed by platform storage | `crates/apps/explorer/src/lib.rs` |
| `crates/apps/notepad` | app UI | note editing and persisted workspace | `crates/apps/notepad/src/lib.rs` |
| `crates/apps/terminal` | app UI | terminal UI, transcript rendering, history/completion controls, and shell-session persistence | `crates/apps/terminal/src/lib.rs` |
| `xtask` | tooling | docs validation, verification workflows, dev-server orchestration | `xtask/src/` |

## Planned Migration Track (ADR-0003)

The current architecture map above remains accurate for shared runtime/app behavior across browser and desktop-hosted implementations.
ADR-0003 adds a staged migration track for desktop distribution via Tauri v2 while preserving the
shared runtime/app crates.

Planned architectural additions:

- Tauri application crate/configuration for desktop packaging and command registration
- Tauri-native host implementation layer for app-state, prefs, cache, and explorer filesystem domains
- staged adapter selection in `platform_storage` so browser and desktop host paths remain explicit

Current migration note:

- Stage 2 scaffold landed: workspace now includes `desktop_tauri` with `tauri.conf.json` + capabilities and dedicated desktop command entrypoints.
- Stage 3 host-domain slices landed: `desktop_tauri` now exposes typed app-state, prefs, cache, and explorer commands with scoped-root filesystem enforcement for explorer operations.
- `platform_storage` now supports `desktop-host-tauri` for app-state, prefs, cache, and explorer transport.

Governance reference:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) (see ADR-0003)

## Runtime Control Flow (Current)

1. `site` parses URL/deep-link input and dispatches runtime actions.
2. `desktop_runtime::reduce_desktop(...)` applies state transitions and returns `RuntimeEffect` intents.
3. `desktop_runtime::window_manager` helpers enforce focus/z-index/snap/resize invariants for each transition.
4. `system_shell` resolves terminal commands against the runtime-owned registry and emits stream events back to the terminal UI.
5. shell host/session effect execution applies reducer intents (persistence, lifecycle dispatch, app-bus routing, focus, deep-link opening, external URLs, sounds).
6. persistence helpers call `platform_storage` (and compatibility localStorage paths where required).
7. host storage/cache/filesystem APIs are accessed through `platform_storage`, typed models from `platform_host`, and environment-specific host implementations (`platform_host_web` or Tauri commands).

## Key Runtime Types and Boundaries

### `desktop_runtime` core

- `DesktopState` -> authoritative shell state snapshot source
- `DesktopSkin` -> typed shell skin discriminator (`modern-adaptive`, `classic-xp`, `classic-95`) persisted in theme state and rendered through `data-skin`
- `WallpaperConfig` -> independent wallpaper asset/render configuration persisted separately from theme state
- `DesktopAction` -> user/system intent applied by reducer
- `RuntimeEffect` -> side-effect intents emitted by reducer
- `DeepLinkState` / `DeepLinkOpenTarget` -> parsed URL open targets
- `AppId` -> runtime application identifier with canonical string mapping (`system.*`)
- `window_manager` helpers -> reusable primitives for focus/z-index normalization, resize, and edge-snap transitions
- `app_runtime` state -> window-scoped lifecycle/inbox signals plus topic subscription routing

### `desktop_app_contract`

- `ApplicationId` -> canonical namespaced dotted app identifier
- `AppModule` -> app registry mount primitive
- `AppMountContext` -> launch params + restored state + lifecycle + inbox + injected `AppServices`
- `AppServices` -> typed app-facing service surface (`window`, `state`, `config`, `theme`, `wallpaper`, `notifications`, `ipc`, `commands`)
- `IpcEnvelope` -> typed IPC schema metadata + request/reply correlation fields
- `AppLifecycleEvent` -> standardized app lifecycle semantics
- `SuspendPolicy` -> manager suspend behavior (`OnMinimize`, `Never`)

### `platform_host` app-state contracts

- `AppStateEnvelope` -> versioned payload wrapper
- `APP_STATE_ENVELOPE_VERSION` -> envelope metadata version
- `AppStateStore` -> async load/save/delete/list contract
- `PrefsStore` -> lightweight key/value JSON preference contract
- `Explorer*` types -> explorer backend/capability/permission/file metadata contracts
- `WallpaperAssetService` -> host boundary for wallpaper import, library management, and resolved asset sources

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
- app/runtime/site hydration should use typed helpers with explicit migration hooks (`load_app_state_with_migration(...)`), not direct envelope-load calls
- low-level compatibility envelope APIs are explicit (`load_app_state_envelope_low_level(...)`, `save_app_state_envelope_low_level(...)`) and reserved for storage/host boundary adapters

See [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) and [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model).

## App Integration Points

To add a new desktop app, changes typically touch:

- root `Cargo.toml` (workspace member)
- `crates/desktop_app_contract` (if extending shared app/runtime contract types)
- `crates/desktop_runtime/Cargo.toml` (dependency/features)
- `crates/desktop_runtime/src/model.rs` (`AppId`, titles, icons)
- `crates/desktop_runtime/src/apps.rs` (module registry + suspend policy + mount wiring)
- `crates/apps/<app>/app.manifest.toml` (manifest-backed metadata and requested capabilities)
- `crates/site/src/web_app.rs` (canonical deep-link app ids)

See [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App).

## Formal Architecture Artifacts

- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Architecture Decision Records (ADR)](Reference-Architecture-Decision-Records)
