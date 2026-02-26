# Tutorial: Trace a Desktop Action End to End

Goal: follow one user action from URL parsing to reducer state transition to runtime side effects and persistence.

## What You Will Learn

- where deep-link parsing happens
- where desktop state transitions are defined
- how effects are separated from state mutation
- how layout/theme/history persistence is routed

## Prerequisites

- you can build or run the project locally
- you have read [Tutorial: Run the Prototype Locally](Tutorial-Run-the-Prototype-Locally) (recommended)

## Step 1: Start with URL Parsing (`site`)

Open `crates/site/src/web_app.rs`.

Focus on:

- `current_url_deep_link()`
- `parse_deep_link_from_parts(...)`
- `parse_open_target(...)`

Key observations:

- `?open=...` query values and hash-based variants are supported
- multiple open targets can be supplied (including comma-separated lists)
- aliases map to `AppId` values (for example `calc`, `term`, `dial`)

Optional validation:

```bash
cargo test -p site parses_query_open_targets -- --nocapture
cargo test -p site parses_hash_path_style_open_target -- --nocapture
```

## Step 2: Find the Reducer Entry Point (`desktop_runtime`)

Open `crates/desktop_runtime/src/reducer.rs`.

Read:

- `reduce_desktop(...)`
- `RuntimeEffect`
- `build_open_request_from_deeplink(...)`

Important architectural rule:

- `reduce_desktop(...)` mutates state and emits **effect intents** (`RuntimeEffect`) instead of directly calling browser APIs.

This keeps desktop semantics testable and separate from browser-specific execution.

## Step 3: Inspect the Deep-Link Translation Boundary

In `build_open_request_from_deeplink(...)`, note how deep-link targets become runtime requests:

- `NotesSlug(slug)` -> opens `AppId::Notepad` and sets `persist_key = notes:<slug>`
- `ProjectSlug(slug)` -> opens `AppId::Explorer` and sets `persist_key = projects:<slug>`

This is where URL-level intent becomes app-specific launch parameters.

## Step 4: Inspect Effect Execution and Persistence Hooks

Open:

- `crates/desktop_runtime/src/components.rs`
- `crates/desktop_runtime/src/persistence.rs`

Look for handling of:

- `RuntimeEffect::PersistLayout`
- `RuntimeEffect::PersistTheme`
- `RuntimeEffect::PersistTerminalHistory`

The persistence layer uses a mixed strategy:

- durable layout snapshots in IndexedDB-backed app-state via `platform_storage`
- compatibility/lightweight prefs in `localStorage` (theme, terminal history, legacy boot keys)

## Step 5: Inspect the Host/Storage Contracts

Open:

- `crates/platform_host/src/storage/app_state.rs`
- `crates/platform_host/src/fs/types.rs`
- `crates/platform_storage/src/lib.rs`

Observe how typed models and helpers expose:

- versioned `AppStateEnvelope`
- stable namespace constants (`system.desktop`, `app.notepad`, etc.)
- explorer cache/prefs constants and backend capability types

## What You Learned

You traced a complete path with clean boundaries:

- `site` parses external input (URL)
- `desktop_runtime` owns state transitions
- `RuntimeEffect` models side-effect intent
- persistence/host layers execute browser-specific behavior

## Where to Go Next

- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- [Reference: System Architecture Map](Reference-System-Architecture-Map)
