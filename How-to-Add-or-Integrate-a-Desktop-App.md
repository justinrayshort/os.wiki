# How to Add or Integrate a Desktop App

## Outcome

You will add or integrate a desktop app so it is represented in the runtime (`AppId` and registry metadata), mountable through the shared app contract (`AppModule` + `AppMountContext`), optionally launchable via deep links, and documented in the appropriate wiki/reference surfaces.

Observable outcome:

- the app crate is part of the workspace
- `desktop_runtime` can identify and mount the app through the contract-driven registry
- launcher/runtime metadata exists for the app
- the app can receive lifecycle/events and send host commands through the shared contract
- optional deep-link aliases resolve to the app
- required docs updates are identified and applied

## Entry Criteria

### Prior Knowledge

- basic Rust workspace editing and Cargo configuration
- basic familiarity with the desktop runtime architecture
- recommended: [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)
- recommended: [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)

### Environment Setup

- terminal opened at the repository root (`/Users/justinshort/os`)
- local branch ready for code + docs changes
- ability to run workspace checks locally

### Dependencies

- Rust toolchain installed
- project web build commands available if you want to test in browser (`cargo web-check` / `cargo dev`)
- a chosen app identifier, title, icon mapping approach, and persistence strategy (if stateful)

## Procedure

### Step 1: Create or reuse the app crate

Create a new crate under `crates/apps/<app_name>` following the existing app crate patterns (`calculator`, `explorer`, `notepad`, `terminal`) or reuse an existing crate being integrated.

Add it to the workspace `members` in the root `Cargo.toml`.

### Step 2: Add the dependency to `desktop_runtime`

Update `crates/desktop_runtime/Cargo.toml`:

- add the dependency on the new app crate
- wire CSR-related features as needed, following existing app dependencies

### Step 3: Add a new `AppId`

Update `crates/desktop_runtime/src/model.rs`:

- add the enum variant to `AppId`
- update `AppId::title()`
- update `AppId::icon_id()`

This makes the app addressable by the runtime and shell UI.

### Step 4: Register launcher and desktop metadata

Update `crates/desktop_runtime/src/apps.rs`:

- add an `AppDescriptor` entry to `APP_REGISTRY`
- choose launcher/desktop icon visibility
- set `single_instance` appropriately
- assign `module` and `suspend_policy`

If the app needs custom default geometry, update `default_open_request(...)` in the same file.

### Step 5: Mount the app through the shared window contract

In `crates/desktop_runtime/src/apps.rs`, provide an app mount function and wire it through `AppModule::new(...)` in the registry entry.

Use `AppMountContext` for:

- `launch_params` (runtime launch payload)
- `restored_state` (manager-owned restore payload)
- `lifecycle` and `inbox` (window lifecycle + app-bus events)
- `host` (command channel back to the runtime)

### Step 6: Add deep-link aliases (optional but recommended)

If the app should be launchable via URL deep links, update `parse_app_id(...)` in `crates/site/src/web_app.rs` with aliases.

Examples already supported include `calc`, `term`, and `dial`.

### Step 7: Add persistence integration (if needed)

If the app persists state:

- emit manager-owned app state via `AppHost::persist_state(...)` so `WindowRecord.app_state` stays authoritative
- read `AppMountContext.restored_state` first during hydration
- keep legacy namespace fallback reads during migration windows when needed
- keep schema/versioning compatibility for any legacy namespace writes retained temporarily
- prefer `AppStateEnvelope` helpers over ad hoc JSON keys

If you introduce a new persisted namespace or schema contract, update documentation accordingly (architecture map, artifact registry, and possibly ADRs for material boundary changes).

### Step 8: Run implementation validation

```bash
cargo check --workspace
cargo test --workspace
cargo web-check
```

If docs changed (recommended for any new app integration), also run:

```bash
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

### Step 9: Update documentation

At minimum, evaluate whether you need to update:

- tutorial/how-to pages for new contributor workflows
- [Reference: System Architecture Map](Reference-System-Architecture-Map) for runtime/storage integration facts
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry) for new formal artifacts
- an ADR if the integration changes architecture or introduces a new platform capability pattern

## Validation

Confirm integration success with verifiable checks:

1. Workspace membership and build wiring are correct.
   - Expected result: `cargo check --workspace` exits with code `0` and the new crate is compiled.
2. Runtime metadata and rendering wiring are complete.
   - Expected result: the new `AppId` exists, `APP_REGISTRY` includes the app, and the app mounts through `AppModule`/`AppMountContext`.
3. Tests pass for the affected workspace scope.
   - Expected result: `cargo test --workspace` exits with code `0` (or targeted tests if you are iterating).
4. Browser/web build validation passes for shell integration changes.
   - Expected result: `cargo web-check` exits with code `0`.
5. Optional deep-link support works (if implemented).
   - Expected result: a URL using the new alias opens the app window in the shell.
6. Lifecycle/host command contract works for the app.
   - Expected result: app can receive lifecycle updates and can dispatch runtime commands (for example title/persist) through `AppHost`.
7. Documentation updates are included when behavior/interfaces changed.
   - Expected result: relevant wiki/reference/ADR pages are updated or explicitly determined to be N/A.

## Next Steps

- Verify broader change readiness: [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- If the app persists state or uses Explorer/file APIs, inspect the storage boundary guidance: [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State)
- Review runtime and boundary rationale: [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview) and [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- Look up exact integration touchpoints: [Reference: System Architecture Map](Reference-System-Architecture-Map)
