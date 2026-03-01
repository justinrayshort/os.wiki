# Explanation: System Architecture Overview

This page is the starting point for the explanation sequence. It gives contributors a mental model of the system before they inspect crate internals, reducer code, or storage implementations.

## What Problem the System Solves

The project delivers an OS-like desktop experience through a shared Rust runtime and app shell that can execute in browser/WASM and Tauri-hosted desktop environments: a windowed shell, launcher-driven apps, deep-link bootstrapping, and persisted state. It is intentionally ambitious in UX while operating inside host constraints (sandboxing, async APIs, capability permissions, WASM runtime behavior, desktop command transport boundaries).

The architecture exists to keep those constraints visible instead of hiding them behind ad hoc UI code.

## The Core Mental Model

Think about the system as six cooperating layers:

1. **Web entry and routing (`site`)**
   - accepts URL input and routes
   - parses deep-link intent
   - bridges browser navigation into runtime actions
2. **Desktop runtime (`desktop_runtime`)**
   - owns desktop state and window orchestration
   - owns independent theme and wallpaper subsystems, including wallpaper preview/apply behavior and built-in wallpaper catalog resolution
   - applies state transitions through the reducer
   - emits runtime effect intents rather than calling browser APIs directly
3. **App contract (`desktop_app_contract`)**
   - defines typed app/runtime integration contracts (`ApplicationId`, `AppModule`, `AppMountContext`, injected `AppServices`, lifecycle/events, IPC envelope)
   - now carries the injected host-service bundle for app-state, prefs, explorer, and cache access so built-in apps do not import `platform_host_web` directly
   - isolates desktop-runtime orchestration concerns from app crate implementation details
4. **Shared UI primitive library (`system_ui`)**
   - defines reusable visual primitives, layout wrappers, guided-flow/disclosure surfaces, and semantic iconography for shell and built-in apps
   - owns the stable `data-ui-*` DOM contract and shared icon catalog used by system applications
4. **App crates (`crates/apps/*`)**
   - render app-specific UI and app-local behavior
   - consume runtime mount context (launch params + restored state + lifecycle + inbox + host callbacks)
5. **Host contracts and implementations (`platform_host`, `platform_host_web`, `desktop_tauri`)**
   - defines typed contracts/models for storage/filesystem/cache/prefs/wallpaper capabilities
   - provides browser-side adapter composition in `platform_host_web` and native transport/bootstrap in `desktop_tauri`
   - is now consumed by `desktop_runtime` through a single injected host bundle (`DesktopHostContext`) rather than ad hoc adapter-factory calls spread across runtime modules
6. **Developer tooling (`xtask`, Cargo aliases, docs/perf workflows)**
   - standardizes local development, verification, documentation, and performance workflows

## Architectural Center of Gravity: State + Effects

A key project choice is that desktop behavior is modeled around state transitions and effect intents.

The runtime reducer (`desktop_runtime::reduce_desktop(...)`) is the architectural center because it:

- applies user/system intents to desktop state
- determines which side effects should happen
- emits `RuntimeEffect` values instead of performing browser I/O inline
- drives standardized window lifecycle transitions (`Mounted`, `Focused`, `Blurred`, `Minimized`, `Restored`, `Suspended`, `Resumed`, `Closing`, `Closed`)

This creates a clear separation:

- desktop semantics live in runtime state/reducer logic
- host-specific execution stays in effect handlers and platform layers

That separation is what makes the system understandable, testable, and evolvable as the host boundary becomes more explicit.

## High-Level Flow (Conceptual)

A typical interaction follows this pattern:

1. Browser URL or UI input enters through `site`.
2. `site` translates that input into runtime actions (for example deep-link application).
3. `desktop_runtime` applies the action to `DesktopState`.
4. The reducer emits `RuntimeEffect` intents (persist layout, lifecycle dispatch, app-bus routing, host requests).
5. Runtime host/session layers execute those effects (window lifecycle signaling, app inbox delivery, topic pub/sub, persistence hooks).
6. Persisted state is stored using typed models and host-contract-backed services.

This pattern is the main architectural thread that connects the rest of the explanation pages.

## Major Crate Responsibilities (Conceptual, Not Exhaustive)

### `crates/site`

- Web app entrypoints and routes
- URL parsing and deep-link translation
- Browser-to-runtime handoff

### `crates/desktop_runtime`

- Desktop state model (`DesktopState` and related runtime data)
- Independent shell preference domains for theme (`DesktopTheme`) and wallpaper (`WallpaperConfig`)
- Action/reducer/effect model (`DesktopAction`, `RuntimeEffect`)
- Appearance-domain reducer transitions now live in a dedicated `reducer/appearance` module instead of staying in the main reducer file
- Runtime container wiring (`runtime_context`) for provider state, effect queues, shell registration, and host bootstrap
- Host execution split between the host bundle (`host`) and effect dispatch helpers (`host/effects`)
- Shell composition and manifest-backed app registry integration
- Lightweight Paint/Connection utility implementations live in a dedicated `apps/placeholders` module instead of living directly in the registry file
- Runtime-owned structured terminal command pack and command-service bridge (`desktop_runtime::shell`)
- Centralized window-manager helpers (`window_manager`) for stack/focus/snap/resize invariants
- App session and pub/sub runtime state (`app_runtime`) for lifecycle and inter-app event delivery
- Runtime-side persistence/focus/deep-link effect handling

### `crates/system_ui`

- Shared shell/app primitives (`AppShell`, `Button`, `TextField`, `TextArea`, `StatusBar`, etc.)
- Guided flow and disclosure primitives for complex surfaces (`DisclosurePanel`, `StepFlow`, `StepFlowStep`, `StepFlowActions`)
- Centralized icon catalog (`Icon`, `IconName`, `IconSize`)
- Stable `data-ui-*` primitive markers consumed by theme CSS and docs validation

### `crates/desktop_app_contract`

- Shared app/runtime contract types (`ApplicationId`, `AppCommand`, `IpcEnvelope`, `AppLifecycleEvent`, `AppMountContext`, `AppServices`, `AppModule`)
- App-facing wallpaper service handles backed by host-owned wallpaper models from `platform_host`
- Typed terminal command/session bridge shared by runtime-owned and app-registered commands
- Stable bridge enabling reusable app integration without reducer/component coupling

### `crates/apps/*`

- App UI implementation and app-specific behavior
- App state serialization/hydration where applicable
- Manager-owned state persistence and lifecycle/event consumption through `desktop_app_contract`
- Runtime-launched surfaces (calculator, explorer, notepad, terminal, placeholders)
- Terminal transcript rendering of structured notices, records, tables, and scalar values

### `crates/platform_host`, `crates/platform_host_web`, and `crates/desktop_tauri`

- Typed host-domain contracts and persisted-state models
- Host-owned wallpaper configuration/library/source models plus wallpaper asset-management traits
- Browser-backed adapter composition for storage/cache/explorer/wallpaper behavior
- Native desktop transport/bootstrap path for the same contract surface

### `crates/platform_host_web` and `crates/desktop_tauri`

- Concrete host implementation paths for browser (`wasm32`) and desktop (Tauri command transport)
- Keep runtime/app crates environment-agnostic by executing host-domain contracts outside reducer logic

### `xtask`

- Rust-native orchestration for docs validation, performance workflows, and contributor command entry points

## Why This Matters for Contributors

With this mental model, contributors can answer the first routing question correctly:

- Runtime behavior change? -> inspect `desktop_runtime`
- URL/deep-link issue? -> inspect `site`
- Browser or desktop host capability issue? -> inspect platform crates
- Workflow/docs validation issue? -> inspect `xtask` + docs/wiki pages

Correct routing reduces accidental coupling and documentation drift.

## Testing Posture (Current)

The repository maintains moderate automated unit/integration coverage, with the highest concentration in runtime reducer/effect behavior and host/storage adapter paths. Contributors should treat this as focused boundary coverage, not full end-to-end exhaustiveness.

## Continue the Narrative

Read next: [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)

Then use [Reference: System Architecture Map](Reference-System-Architecture-Map) when you need exact crate/type names and stability constraints.
