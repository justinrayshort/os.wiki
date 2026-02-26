# How to Investigate Persistence and Explorer State

Use this guide when debugging saved desktop layout state, app-state envelopes, or Explorer backend behavior.

## Outcome

You can identify whether a problem is in URL/deep-link parsing, reducer behavior, runtime effect execution, or browser persistence/cache/explorer adapters.

## Step 1: Identify the Failing Symptom

Classify the issue before changing code:

- window layout does not restore
- theme or terminal history does not persist
- app-specific state not restored
- Explorer cannot list/read/write files
- native filesystem mount or permission flow fails
- Explorer preview cache behaves unexpectedly

## Step 2: Check the Boundary Layer Involved

Use this quick map:

| Symptom | Start reading here |
| --- | --- |
| URL open behavior | `crates/site/src/web_app.rs` |
| Window open / focus / reducer state | `crates/desktop_runtime/src/reducer.rs` |
| Effect execution / hydration | `crates/desktop_runtime/src/components.rs` |
| Layout/theme/history persistence hooks | `crates/desktop_runtime/src/persistence.rs` |
| App-state envelope contracts | `crates/platform_host/src/storage/app_state.rs` |
| Explorer backend types and constants | `crates/platform_host/src/fs/types.rs` |
| Browser bridge implementation | `crates/platform_storage/src/wasm_bridge.rs` |

## Step 3: Verify Persistence Compatibility Assumptions

Important current compatibility invariants (also documented in ADR-0002):

- IndexedDB database name: `retrodesk_os`
- object stores: `app_state`, `vfs_nodes`, `fs_config`
- stable namespaces include `system.desktop`, `app.calculator`, `app.notepad`, `app.explorer`, `app.terminal`, `app.paint`

If your change alters these, stop and document the migration strategy before proceeding.

## Step 4: Inspect Desktop Runtime Persistence Paths

In `crates/desktop_runtime/src/persistence.rs`, verify which data is stored where:

- durable desktop layout snapshot -> `platform_storage` app-state envelope (IndexedDB-backed)
- theme -> `localStorage` key `retrodesk.theme.v1`
- terminal history -> `localStorage` key `retrodesk.terminal_history.v1`
- legacy boot snapshot compatibility -> `retrodesk.layout.v1`

This split is intentional during the current host-boundary migration.

## Step 5: Inspect Explorer Capability and Permission State

`crates/platform_host/src/fs/types.rs` defines the core Explorer backend model:

- `ExplorerBackend` (`native-fs-access` vs `indexed-db-virtual`)
- `ExplorerPermissionState` (`granted`, `prompt`, `denied`, `unsupported`, `virtual`)
- `EXPLORER_CACHE_NAME` and `EXPLORER_PREFS_KEY`
- preview cache key format via `explorer_preview_cache_key(...)`

If Explorer behavior differs by browser, check whether the capability/permission state explains the result.

## Step 6: Reproduce with Focused Tests (When Available)

Examples:

```bash
cargo test -p site parses_query_open_targets -- --nocapture
cargo test -p desktop_runtime --lib
cargo test -p platform_host --lib
```

Use broader workspace tests when the failure spans multiple layers.

## Step 7: Document the Outcome

When you fix or change persistence behavior:

- update [Reference: System Architecture Map](Reference-System-Architecture-Map) if contracts changed
- update [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model) if rationale changed
- add/update an ADR if the storage/host boundary design changes materially
