# Explanation: System Architecture Overview

This page explains the current architectural shape of the project and the responsibilities of each major crate.

## High-Level Model

The system is a browser-hosted desktop shell implemented in Rust and rendered with Leptos. It behaves like a small OS-like environment, but it is constrained by browser APIs, permissions, and the web sandbox.

At a high level:

- `site` accepts web routes and URL input
- `desktop_runtime` owns desktop state transitions and shell UI composition
- app crates render window content and manage app-specific logic
- platform crates provide browser-facing storage/cache/filesystem behavior
- `xtask` standardizes developer and documentation workflows

## Architectural Principle: State and Effects Are Separated

`desktop_runtime::reduce_desktop(...)` is the authoritative state transition engine for desktop behavior. It mutates state and emits `RuntimeEffect` values (for example persistence and deep-link execution intents) rather than directly calling browser APIs.

This separation improves:

- testability (pure-ish reducer semantics)
- maintainability (browser logic localized elsewhere)
- future host abstraction migration (see ADR-0002)

## Current Layering (Practical View)

### Web entry and routing (`crates/site`)

Responsibilities:

- Leptos root component setup
- route handling (`/`, `/notes/:slug`, `/projects/:slug`)
- URL deep-link parsing (`?open=...`, hash variants)
- bridging URL intent into runtime actions

### Desktop runtime (`crates/desktop_runtime`)

Responsibilities:

- desktop state model (`DesktopState`, window records, theme/preferences)
- reducer/actions/effects (`reduce_desktop`, `DesktopAction`, `RuntimeEffect`)
- app registry and runtime window rendering switch
- shell components and runtime effect execution
- persistence hooks for layout/theme/history

### Apps (`crates/apps/*`)

Responsibilities:

- app-specific UI and state behavior
- serialization/hydration logic where applicable
- launch parameter handling from runtime windows

Current mounted apps:

- Calculator
- Explorer
- Notepad
- Terminal

Placeholder panels currently scaffold future behavior:

- Paint (state schema scaffold)
- Dial-up

### Platform contracts and storage (`crates/platform_host`, `crates/platform_storage`)

Responsibilities:

- typed host-domain contracts and models (`platform_host`)
- app-state envelope contracts and namespace stability
- explorer backend and permission models
- browser storage/cache/filesystem adapters (`platform_storage`)

The codebase is in an incremental migration toward a more explicit host abstraction. See [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model) and [ADR Register](Reference-Architecture-Decision-Records).

## Why This Architecture Exists

The system needs to balance two constraints:

- OS-like UX and stateful behavior in the desktop shell
- browser-native limitations (permissions, async storage, sandboxed APIs)

The current architecture uses a reducer/effect pattern and typed storage models to keep this boundary visible while remaining practical for a prototype that is still evolving.

## Where to Find Exact Facts

Use these reference pages when you need exact details rather than conceptual framing:

- [Reference: System Architecture Map](Reference-System-Architecture-Map)
- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
