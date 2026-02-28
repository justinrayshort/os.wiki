# Tutorial: Trace a Desktop Action End to End

## Outcome

You will trace a real user action from URL parsing through desktop state transitions, runtime effect emission, and persistence/host execution boundaries.

Observable outcome:

- you can identify the deep-link parsing entry points in `site`
- you can identify the reducer entry point and effect model in `desktop_runtime`
- you can explain where host-specific persistence work happens and where it does not
- you can name the key host contract and adapter files involved in the flow

## Entry Criteria

### Prior Knowledge

- basic Rust source navigation
- basic familiarity with running the project locally
- recommended: complete [Tutorial: Run the Prototype Locally](Tutorial-Run-the-Prototype-Locally)

### Environment Setup

- repository checkout available locally
- terminal opened at the repository root (`/Users/justinshort/os`)
- editor or code browser available for reading source files

### Dependencies

- Rust toolchain installed (for optional tests)
- local source tree includes `crates/site`, `crates/desktop_runtime`, `crates/platform_host`, and `crates/platform_host_web`

## Procedure

### Step 1: Start with URL parsing in `site`

Open `crates/site/src/web_app.rs`.

Focus on:

- `current_url_deep_link()`
- `parse_deep_link_from_parts(...)`
- `parse_open_target(...)`

Key observations to capture:

- `?open=...` query values and hash-based variants are supported
- multiple open targets can be supplied (including comma-separated lists)
- aliases map to canonical `ApplicationId` targets (for example `system.calculator`, `system.terminal`, `system.dialup`)

Optional validation tests:

```bash
cargo test -p site parses_query_open_targets -- --nocapture
cargo test -p site parses_hash_path_style_open_target -- --nocapture
```

### Step 2: Find the reducer entry point in `desktop_runtime`

Open `crates/desktop_runtime/src/reducer.rs`.

Read:

- `reduce_desktop(...)`
- `RuntimeEffect`
- `build_open_request_from_deeplink(...)`

Architectural rule to verify:

- `reduce_desktop(...)` mutates desktop state and emits **effect intents** (`RuntimeEffect`) instead of directly invoking browser APIs.

### Step 3: Inspect the deep-link translation boundary

In `build_open_request_from_deeplink(...)`, observe how URL-level intent becomes runtime app-open requests.

Examples to confirm:

- `NotesSlug(slug)` -> opens `system.notepad` with `persist_key = notes:<slug>`
- `ProjectSlug(slug)` -> opens `system.explorer` with `persist_key = projects:<slug>`

This is the translation point between external URL intent and app-specific runtime parameters.

### Step 4: Inspect effect execution and persistence hooks

Open:

- `crates/desktop_runtime/src/components.rs`
- `crates/desktop_runtime/src/persistence.rs`

Look for handling of:

- `RuntimeEffect::PersistLayout`
- `RuntimeEffect::PersistTheme`
- `RuntimeEffect::PersistTerminalHistory`

Confirm the mixed persistence strategy:

- durable layout snapshots via the configured app-state store (IndexedDB-backed in the browser host)
- compatibility/lightweight prefs in `localStorage` (theme, terminal history, legacy boot keys)

### Step 5: Inspect host contracts and browser adapters

Open:

- `crates/platform_host/src/storage/app_state.rs`
- `crates/platform_host/src/fs/types.rs`
- `crates/platform_host_web/src/adapters.rs`

Observe the typed models and helpers used to keep storage/filesystem concepts explicit:

- versioned `AppStateEnvelope`
- stable namespace constants (`system.desktop`, `app.notepad`, etc.)
- explorer backend/capability/permission types and cache/prefs conventions

## Validation

Confirm you completed the trace by verifying all of the following:

1. You can point to the URL parsing entry points in `crates/site/src/web_app.rs`.
   - Expected result: you identified the functions listed in Step 1 and can describe which one parses open targets.
2. You can point to the reducer entry point and effect type.
   - Expected result: you identified `reduce_desktop(...)` and `RuntimeEffect` in `crates/desktop_runtime/src/reducer.rs`.
3. You can show where deep-link slugs become app-specific open requests.
   - Expected result: you identified `build_open_request_from_deeplink(...)` and at least one slug mapping (`notes` or `projects`).
4. You can show at least one runtime effect persistence handler and at least one browser-facing persistence helper path.
   - Expected result: you identified effect handling in `crates/desktop_runtime/src/components.rs` or `crates/desktop_runtime/src/persistence.rs` and a related type/helper in `platform_host` or `platform_host_web`.
5. Optional command validation (if you ran tests) exits successfully.
   - Expected result: selected `cargo test -p site ...` commands exit with code `0`.

## Next Steps

- Continue the tutorial sequence with docs workflow practice: [Tutorial: First Documentation Change](Tutorial-First-Documentation-Change)
- Read the architecture narrative behind this trace: [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- Go deeper on the persistence/host boundary you just inspected: [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- Look up exact crate/type responsibilities: [Reference: System Architecture Map](Reference-System-Architecture-Map)
