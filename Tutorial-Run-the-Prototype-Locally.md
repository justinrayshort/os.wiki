# Tutorial: Run the Prototype Locally

## Outcome

You will start the local browser prototype, open multiple desktop apps, and verify that deep-link bootstrapping and basic shell behavior work on your machine.

Observable outcome:

- the local dev server starts successfully
- the desktop shell loads in a browser
- launcher apps open in desktop windows
- deep-link URLs (`?open=...` / hash variants) open the expected targets

## Entry Criteria

### Prior Knowledge

- basic terminal usage
- basic Rust/Cargo command usage
- no project-specific architecture knowledge is required

### Environment Setup

- repository checkout available locally
- terminal opened at the repository root (`/Users/justinshort/os`)
- browser available for local testing

### Dependencies

- Rust toolchain installed
- `wasm32-unknown-unknown` target and web tooling (`trunk`), or use `cargo setup-web`
- git submodules available (for full docs workspace consistency)

## Procedure

### Step 1: Prepare the environment

From the repository root:

```bash
git submodule update --init --recursive
cargo setup-web
```

This initializes the wiki submodule and installs/checks the web build prerequisites used by the prototype workflow.

### Step 2: Start the prototype

Use the foreground dev workflow:

```bash
cargo dev
```

Alternative managed background workflow:

```bash
cargo dev start
cargo dev status
```

### Step 3: Open the desktop shell

Open the local URL shown by the dev server (typically a `trunk` local address).

Confirm the desktop shell loads and that you can open launcher entries such as:

- Calculator
- Explorer
- Notepad
- Terminal

### Step 4: Try deep links

Open URLs that trigger desktop windows from the query/hash parser in `crates/site/src/web_app.rs`.

Examples:

- `/?open=calculator`
- `/?open=explorer,terminal`
- `/?open=notes:hello-world&open=terminal`
- `/#/open/notes:hello-world`

### Step 5: Verify canonical routes link back into the desktop

Visit a canonical route (placeholder content today):

- `/notes/example-note`
- `/projects/example-project`

Use the "Open in Desktop" link to confirm the route maps back to deep-link targets.

### Step 6: Capture the mental model you just exercised

You have now used this path:

1. `site` parses URL/deep-link input.
2. `desktop_runtime` receives `DesktopAction::ApplyDeepLink`.
3. The reducer opens windows and emits runtime effects.
4. Runtime persistence hooks save layout/theme/history via browser storage helpers.

## Validation

Run this validation in the browser and terminal before moving on:

1. Confirm the dev command is still running without fatal errors.
   - Expected result: `cargo dev` remains active (or `cargo dev status` reports the managed process as running).
2. Open at least two launcher apps from the desktop shell.
   - Expected result: separate windows appear and can be focused/moved.
3. Load `/?open=calculator`.
   - Expected result: Calculator opens automatically on shell load.
4. Load `/?open=explorer,terminal`.
   - Expected result: both Explorer and Terminal windows open.
5. Visit `/notes/example-note` (or `/projects/example-project`) and click "Open in Desktop".
   - Expected result: browser navigation returns to the desktop route and opens the corresponding app target.

If any of these fail, use [Reference: Commands and Verification](Reference-Commands-and-Verification) to check command entry points and [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks) for targeted validation.

## Next Steps

- Continue the tutorial sequence: [Tutorial: Trace a Desktop Action End to End](Tutorial-Trace-a-Desktop-Action-End-to-End)
- Build the architectural mental model behind what you just observed: [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- If your immediate goal is contributor verification workflows, switch to: [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
