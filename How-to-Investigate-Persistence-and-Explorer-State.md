# How to Investigate Persistence and Explorer State

## Outcome

You will diagnose a persistence or Explorer-state issue by locating the failing layer (URL parsing, runtime reducer/effects, persistence hooks, host contracts, or browser adapters) and collecting enough evidence to fix it safely or escalate it as a boundary/compatibility issue.

Observable outcome:

- the symptom is classified clearly
- the likely boundary layer is identified
- compatibility invariants are checked before changing storage contracts
- at least one reproduction path (manual or test) is captured
- resulting fix or escalation path is documented

## Entry Criteria

### Prior Knowledge

- basic Rust source navigation
- basic understanding of the runtime/effect model
- recommended: [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)
- recommended: [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)

### Environment Setup

- terminal opened at the repository root (`/Users/justinshort/os`)
- editor available for inspecting runtime/platform source files
- a reproducible symptom (manual steps, failing scenario, or test)

### Dependencies

- Rust toolchain installed (for targeted tests)
- access to a browser/runtime environment if the issue is browser-specific
- relevant source crates available locally (`site`, `desktop_runtime`, `platform_host`, `platform_host_web`, `desktop_tauri`)

## Procedure

### Step 1: Identify the failing symptom precisely

Classify the issue before changing code. Common symptom classes:

- window layout does not restore
- theme or terminal history does not persist
- app-specific state is not restored
- Explorer cannot list/read/write files
- native filesystem mount or permission flow fails
- Explorer preview cache behaves unexpectedly

Write down one reproducible scenario in concrete terms (for example: "Open Notepad, move window, refresh page, layout resets").

### Step 2: Check the likely boundary layer involved

Use this quick routing map:

| Symptom | Start reading here |
| --- | --- |
| URL open behavior | `crates/site/src/web_app.rs` |
| Window open/focus/reducer state | `crates/desktop_runtime/src/reducer.rs` |
| Effect execution/hydration | `crates/desktop_runtime/src/components.rs` |
| Layout/theme/history persistence hooks | `crates/desktop_runtime/src/persistence.rs` |
| App-state envelope contracts | `crates/platform_host/src/storage/app_state.rs` |
| Explorer backend types/constants | `crates/platform_host/src/fs/types.rs` |
| Browser bridge implementation | `crates/platform_host_web/src/bridge/` |

### Step 3: Verify persistence compatibility assumptions before editing contracts

Current compatibility invariants (also documented in ADR-0002) include:

- IndexedDB database name: `retrodesk_os`
- object stores: `app_state`, `vfs_nodes`, `fs_config`
- stable namespaces including `system.desktop` and `app.paint`
- legacy compatibility namespaces including `app.calculator`, `app.notepad`, `app.explorer`, and `app.terminal`

If your intended fix changes any of these, stop and document a migration strategy before proceeding.

### Step 4: Inspect runtime persistence paths

In `crates/desktop_runtime/src/persistence.rs`, confirm which data is stored where:

- durable desktop layout snapshot -> configured `AppStateStore` implementation (IndexedDB-backed in the browser host)
- built-in app window/session state -> manager-owned desktop snapshot via `restored_state` + `persist_window_state`
- theme -> `localStorage` key `retrodesk.theme.v1`
- terminal history -> `localStorage` key `retrodesk.terminal_history.v1`
- legacy boot snapshot compatibility -> `retrodesk.layout.v1`
- typed app hydrate helpers should use `platform_host::load_app_state_with_migration(...)` with explicit legacy-schema handling.
- direct low-level envelope-load calls are boundary-only compatibility surfaces; app/runtime/site crates should not bypass typed helpers.

This mixed persistence path is intentional for compatibility-sensitive namespaces and legacy boot
restore.

### Step 5: Inspect Explorer capability and permission state

In `crates/platform_host/src/fs/types.rs`, inspect:

- `ExplorerBackend` (`native-fs-access` vs `indexed-db-virtual`)
- `ExplorerPermissionState` (`granted`, `prompt`, `denied`, `unsupported`, `virtual`)
- `EXPLORER_CACHE_NAME` and `EXPLORER_PREFS_KEY`
- preview cache key format via `explorer_preview_cache_key(...)`

If behavior differs by browser/environment, confirm whether capability or permission state explains the result.

### Step 6: Reproduce with focused tests (when available)

Examples:

```bash
cargo test -p site parses_query_open_targets -- --nocapture
cargo test -p desktop_runtime --lib
cargo test -p platform_host --lib
```

Use broader workspace tests when the issue spans multiple layers.

### Step 7: Document the investigation result and required follow-up

When you fix or change persistence behavior, update the right docs surfaces:

- [Reference: System Architecture Map](Reference-System-Architecture-Map) if contracts or invariants changed
- [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model) if rationale or migration framing changed
- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records) (and an ADR in `docs/adr/*`) if the storage/host boundary design changes materially

## Validation

Confirm the investigation is complete with evidence, not intuition:

1. The symptom is documented as a reproducible scenario.
   - Expected result: a concrete reproduction statement exists (manual steps and expected/actual behavior).
2. The likely failing layer is identified.
   - Expected result: you can point to at least one source file from the routing map as the primary investigation target.
3. Compatibility invariants were checked before any storage contract change.
   - Expected result: you explicitly verified whether DB/object-store/namespaces would change.
4. At least one reproduction or diagnostic command was run (when applicable).
   - Expected result: targeted tests or manual reproduction steps produce consistent behavior.
5. The outcome is routed to the correct next action.
   - Expected result: fix implemented with docs updates, or escalation documented as ADR/boundary change work.

## Next Steps

- For architectural rationale and migration constraints: [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- For exact contract and crate locations: [Reference: System Architecture Map](Reference-System-Architecture-Map)
- For boundary-changing work requiring governance: [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- For final pre-PR verification after a fix: [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
