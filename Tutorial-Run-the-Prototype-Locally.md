# Tutorial: Run the Prototype Locally

Goal: start the browser prototype, open a few desktop apps, and confirm the main shell/persistence workflow is working on your machine.

## What You Will Learn

- how to start the local WASM/Leptos dev server
- how the desktop shell boots in the browser
- how deep links open apps (`?open=...`)
- where to look next in the docs for architecture and reference details

## Prerequisites

- Rust toolchain installed
- `wasm32-unknown-unknown` target and `trunk` (or use `cargo setup-web`)
- repository checkout

## Step 1: Prepare the Environment

From the repository root:

```bash
git submodule update --init --recursive
cargo setup-web
```

The submodule step ensures the wiki content is available locally as part of the full documentation workspace.

## Step 2: Start the Prototype

Use the foreground dev workflow:

```bash
cargo dev
```

Alternative managed background workflow:

```bash
cargo dev start
cargo dev status
```

## Step 3: Open the Desktop Shell

Open the local URL shown by the dev server (typically a `trunk` local address).

Confirm the desktop shell loads and you can open launcher entries such as:

- Calculator
- Explorer
- Notepad
- Terminal

## Step 4: Try Deep Links

Open URLs that trigger desktop windows from the query/hash parser in `crates/site/src/web_app.rs`.

Examples:

- `/?open=calculator`
- `/?open=explorer,terminal`
- `/?open=notes:hello-world&open=terminal`
- `/#/open/notes:hello-world`

Expected result: the shell applies the deep link and opens corresponding windows.

## Step 5: Verify Canonical Routes Link Back into the Desktop

Visit a canonical route (placeholder content today):

- `/notes/example-note`
- `/projects/example-project`

Use the "Open in Desktop" link to confirm the route maps back to deep-link targets.

## Step 6: Build a Mental Model

You just exercised this flow:

1. `site` parses URL deep links
2. `desktop_runtime` receives `DesktopAction::ApplyDeepLink`
3. reducer emits effects and opens windows
4. runtime persistence hooks save layout/theme/history via browser storage helpers

Read [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End) next to inspect the code path.

## Troubleshooting (Basic)

- Build/tooling issues: see [Reference: Commands and Verification](Reference-Commands-and-Verification)
- Docs/workflow checks before a PR: see [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
