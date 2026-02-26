# How to Add or Integrate a Desktop App

Use this guide to add a new desktop app crate or integrate an existing app into the desktop shell runtime.

## Outcome

A new app is represented in the runtime (`AppId`, registry metadata, renderer hookup), is launchable from the shell, and has documentation updates linked from the wiki.

## Preconditions

- You understand the existing shell flow at a high level
- You can build the workspace locally
- You have chosen an app identifier, title, and persistence strategy

Recommended background reading:

- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Reference: System Architecture Map](Reference-System-Architecture-Map)

## Step 1: Create or Reuse the App Crate

Create a new crate under `crates/apps/<app_name>` following the pattern used by existing app crates (`calculator`, `explorer`, `notepad`, `terminal`).

Then add it to the workspace in the root `Cargo.toml` `members` list.

## Step 2: Add the Dependency to `desktop_runtime`

Update `crates/desktop_runtime/Cargo.toml`:

- add a dependency on the new app crate
- wire any feature flags needed for CSR (follow existing app dependencies)

## Step 3: Add a New `AppId`

Update `crates/desktop_runtime/src/model.rs`:

- add the enum variant to `AppId`
- update `AppId::title()`
- update `AppId::icon_id()`

This makes the app addressable throughout the shell.

## Step 4: Register Launcher/Desktop Metadata

Update `crates/desktop_runtime/src/apps.rs`:

- add an `AppDescriptor` entry to `APP_REGISTRY`
- choose launcher and desktop icon visibility
- set `single_instance` appropriately

If the app needs custom default geometry, update `default_open_request(...)` in the same file.

## Step 5: Render the App in the Runtime Switch

In `crates/desktop_runtime/src/apps.rs`, update `render_window_contents(...)` to return the new app component for the new `AppId` variant.

## Step 6: Add Deep-Link Aliases (Optional but Recommended)

If the app should be launchable via URL deep links, update `parse_app_id(...)` in `crates/site/src/web_app.rs` with aliases.

Examples already supported include `calc`, `term`, and `dial`.

## Step 7: Add Persistence (If Needed)

If the app persists state:

- choose a stable namespace (see `platform_host::storage::app_state` constants for examples)
- preserve schema versioning rules
- use `AppStateEnvelope` helpers instead of ad hoc JSON keys where possible

If you introduce a new persisted namespace or schema contract, document it in:

- [Reference: System Architecture Map](Reference-System-Architecture-Map) (storage section)
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry) if a new formal artifact is added

## Step 8: Validate

```bash
cargo check --workspace
cargo test --workspace
cargo web-check
```

If docs changed (recommended for any new app), also run:

```bash
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

## Step 9: Update Documentation

At minimum:

- add/update a how-to or tutorial if the app introduces a user-visible workflow
- update architecture/reference pages if it changes runtime boundaries
- add an ADR if the integration changes architecture or introduces a new platform capability pattern

## Common Mistakes

- adding the app crate but not wiring `AppId` title/icon mappings
- registering metadata but forgetting `render_window_contents(...)`
- adding a new storage key without documenting compatibility expectations
- changing behavior without updating wiki/reference pages in the same PR
