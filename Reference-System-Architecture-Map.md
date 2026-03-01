# Reference: System Architecture Map

This page is a neutral, architecture-aligned map of the current project structure and key runtime/storage contracts across browser (`wasm32`) and Tauri-hosted execution modes.

## Workspace Crates (Current)

| Crate | Role | Primary responsibilities | Key docs path |
| --- | --- | --- | --- |
| `site` | web entry | Leptos app root, routes, deep-link parsing, browser mount | `crates/site/src/web_app.rs` |
| `desktop_runtime` | shell runtime | state model, reducer/effects, app registry, shell UI, persistence hooks | `crates/desktop_runtime/src/` |
| `system_ui` | shared UI primitives | reusable shell/app components, centralized icons, stable `data-ui-*` primitive contract, guided-flow/disclosure primitives for complex setup surfaces | `crates/system_ui/src/lib.rs` |
| `desktop_app_contract` | app/runtime contract | typed app mount context, service-injection APIs, lifecycle/events, IPC envelope, suspend policy, registration descriptor | `crates/desktop_app_contract/src/lib.rs` |
| `system_shell_contract` | shell contract | command metadata, shell request/completion/error/event types shared across runtime and terminal UI | `crates/system_shell_contract/src/lib.rs` |
| `shrs_core_headless` | shell parsing | headless argv/token parsing and shell-session evaluation helpers without native TTY bindings | `crates/shrs_core_headless/src/lib.rs` |
| `system_shell` | shell engine | command registry, per-session execution state, dynamic registration, async streaming, cancellation | `crates/system_shell/src/lib.rs` |
| `desktop_tauri` | desktop host shell | Tauri app bootstrap, desktop window/capability configuration, Trunk build handoff for desktop packaging | `crates/desktop_tauri/` |
| `platform_host` | host contracts | typed storage/cache/fs/session/time/wallpaper contracts and models | `crates/platform_host/src/` |
| `platform_host_web` | browser host impl | browser (`wasm32`) implementations of `platform_host` contracts, including wallpaper import/library behavior | `crates/platform_host_web/src/` |
| `crates/apps/calculator` | app UI | calculator UI and persistence integration | `crates/apps/calculator/src/lib.rs` |
| `crates/apps/explorer` | app UI | explorer UI backed by platform storage | `crates/apps/explorer/src/lib.rs` |
| `crates/apps/notepad` | app UI | note editing and persisted workspace | `crates/apps/notepad/src/lib.rs` |
| `crates/apps/terminal` | app UI | terminal UI, transcript rendering, history/completion controls, and shell-session persistence | `crates/apps/terminal/src/lib.rs` |
| `xtask` | tooling | docs validation, verification workflows, dev-server orchestration | `xtask/src/` |

## Host Boundary Shape (Current)

The current architecture map above reflects the post-facade host boundary:

- `platform_host` is the typed source of truth for host contracts and shared persisted-state models
- `platform_host_web` owns browser-side adapter selection and implementation wiring
- `desktop_tauri` owns native desktop bootstrap and Tauri command transport

Governance reference:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) (see ADR-0002 and ADR-0003)

## Runtime Control Flow (Current)

1. `site` parses URL/deep-link input and dispatches runtime actions.
2. `desktop_runtime::reduce_desktop(...)` applies state transitions and returns `RuntimeEffect` intents.
3. `desktop_runtime::window_manager` helpers enforce focus/z-index/snap/resize invariants for each transition.
4. `system_shell` resolves terminal commands against the runtime-owned registry and emits stream events back to the terminal UI.
5. shell host/session effect execution applies reducer intents (persistence, lifecycle dispatch, app-bus routing, focus restoration to app primary inputs, deep-link opening, external URLs, sounds).
6. persistence helpers call host-contract-backed stores and compatibility localStorage paths where required.
7. host storage/cache/filesystem APIs are accessed through typed models from `platform_host` and environment-specific implementations selected in `platform_host_web` or executed through Tauri commands.
8. wallpaper metadata, import, and delete flows now patch runtime library state from typed mutation results; full library snapshots remain for bootstrap/listing.
9. runtime provider/context wiring now lives in a dedicated runtime container module instead of sharing a file with the shell UI composition.
10. host runtime-effect dispatch now lives in a dedicated `host/effects` module instead of being inlined into the host bundle definition.
11. appearance-domain reducer transitions now live in `reducer/appearance` instead of being inlined into the main reducer body.

## Key Runtime Types and Boundaries

### `desktop_runtime` core

- `DesktopState` -> authoritative shell state snapshot source
- `DesktopSkin` -> typed shell skin discriminator (`soft-neumorphic`, `modern-adaptive`, `classic-xp`, `classic-95`) persisted in theme state and rendered through `data-skin`; `soft-neumorphic` is the default for fresh state and legacy theme payloads that omitted `skin`
- `system_ui` primitives -> shared component surface consumed by built-in apps and shell-adjacent UI (`AppShell`, `Button`, `TextField`, `TextArea`, `StatusBar`, `DisclosurePanel`, `StepFlow`, `Icon`)
- `WallpaperConfig` -> independent wallpaper asset/render configuration persisted separately from theme state
- `DesktopAction` -> user/system intent applied by reducer
- `RuntimeEffect` -> side-effect intents emitted by reducer
- `DeepLinkState` / `DeepLinkOpenTarget` -> parsed URL open targets
- `ApplicationId` -> canonical namespaced application identifier used across runtime, app contracts, and deep-link targets
- `window_manager` helpers -> reusable primitives for focus/z-index normalization, resize, and edge-snap transitions
- `app_runtime` state -> window-scoped lifecycle/inbox signals plus topic subscription routing

### `desktop_app_contract`

- `ApplicationId` -> canonical namespaced dotted app identifier
- `AppModule` -> app registry mount primitive
- `AppMountContext` -> launch params + restored state + lifecycle + inbox + reactive capability snapshot + injected `AppServices`
- `AppServices` -> typed app-facing service surface (`window`, `state`, `config`, `app_state`, `prefs`, `explorer`, `cache`, `theme`, `wallpaper`, `notifications`, `ipc`, `commands`) backed by host-owned models from `platform_host`; `config` now supports typed namespaced reads and runtime-mediated writes without direct `platform_host_web` imports in app crates, and `capabilities()` exposes runtime-granted plus host-available capability state
- `DesktopHostContext` -> runtime-owned host bundle that injects the selected app-state, prefs, explorer, cache, external URL, notification, and wallpaper adapters into runtime subsystems
- `IpcEnvelope` -> typed IPC schema metadata + request/reply correlation fields
- `AppLifecycleEvent` -> standardized app lifecycle semantics
- `SuspendPolicy` -> manager suspend behavior (`OnMinimize`, `Never`)

### `platform_host` host-domain contracts

- `AppStateEnvelope` -> versioned payload wrapper
- `APP_STATE_ENVELOPE_VERSION` -> envelope metadata version
- `AppStateStore` -> async load/save/delete/list contract
- `PrefsStore` -> lightweight key/value JSON preference contract
- `Explorer*` types -> explorer backend/capability/permission/file metadata contracts
- `WallpaperConfig` / `WallpaperLibrarySnapshot` / related wallpaper models -> host-owned wallpaper domain types shared across runtime and host implementations
- `WallpaperAssetService` -> host boundary for wallpaper import, library management, and resolved asset sources

## Persistence and Storage Contracts (Current)

### Stable app-state namespaces

Defined in `platform_host::storage::app_state`:

- `system.desktop`
- legacy compatibility namespaces: `app.calculator`, `app.notepad`, `app.explorer`, `app.terminal`
- `app.paint`

Current built-in app window/session state is manager-owned and round-trips through the desktop
layout snapshot rather than direct per-app namespace writes.

### Storage compatibility invariants (active migration constraint)

- IndexedDB database: `retrodesk_os`
- object stores: `app_state`, `vfs_nodes`, `fs_config`
- preserve envelope shape and namespace semantics during host-boundary migration
- app/runtime/site hydration should use typed helpers with explicit migration hooks (`load_app_state_with_migration(...)`), not direct envelope-load calls
- low-level envelope access remains a boundary-only compatibility concern; app/runtime/site crates should use typed load/save helpers instead of raw envelope calls

See [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) and [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model).

## App Integration Points

To add a new desktop app, changes typically touch:

- root `Cargo.toml` (workspace member)
- `crates/desktop_app_contract` (if extending shared app/runtime contract types)
- `crates/desktop_runtime/Cargo.toml` (dependency/features)
- `crates/apps/<app>/app.manifest.toml` (authoritative metadata and requested capabilities)
- `crates/desktop_runtime/build.rs` (generated manifest catalog output)
- `crates/desktop_runtime/src/apps.rs` (module registry + manifest-backed metadata + mount wiring)
- `crates/desktop_runtime/src/apps/placeholders.rs` (lightweight Paint/Connection utility surfaces kept separate from registry metadata)
- `crates/site/src/web_app.rs` (canonical deep-link app ids)

See [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App).

## Formal Architecture Artifacts

- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Architecture Decision Records (ADR)](Reference-Architecture-Decision-Records)
- [`docs/reference/system-architecture-assessment-and-target-state.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/system-architecture-assessment-and-target-state.md)
