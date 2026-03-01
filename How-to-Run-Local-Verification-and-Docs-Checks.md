# How to Run Local Verification and Docs Checks

## Outcome

You will run the appropriate local verification workflow for your change scope and confirm whether the repository passes the required Rust, docs, and wiki checks before opening or updating a pull request.

Observable outcome:

- you can select the correct verification entry point (`verify-fast`, `verify`, or explicit docs checks) and override desktop fast-path behavior when needed
- required commands complete successfully for your change scope
- you can identify and triage failures to the correct subsystem (wiki/docs/rustdoc/code)

## Entry Criteria

### Prior Knowledge

- basic Cargo command usage
- basic understanding of your change scope (code, docs, wiki, performance, or mixed)
- recommended: read [Reference: Commands and Verification](Reference-Commands-and-Verification)

### Environment Setup

- terminal opened at the repository root (`/Users/justinshort/os`)
- repository checkout is up to date enough to run local checks
- external wiki checkout available if your change touches wiki/docs content

### Dependencies

- Rust toolchain installed
- repo aliases/xtask available from the workspace (default in this repository)
- optional web tooling if you plan to run `cargo web-check` / `cargo web-build`

## Procedure

### Step 1: Inspect wiki content when docs/wiki are in scope

If your change touches wiki or documentation artifacts, inspect the configured external wiki checkout first:

```bash
cargo wiki status
```

If the checkout is missing locally and you need wiki authoring or validation, create it with:

```bash
cargo wiki clone
```

### Step 2: Select the verification path for your change scope

Use this selection logic:

- active inner-loop on changed crates/docs -> `cargo flow`
- small code change (pre-commit confidence) -> `cargo verify-fast` (desktop host checks are auto-included only when desktop/host-boundary trigger paths changed)
- larger / merge-ready change -> `cargo verify`
- docs-focused change -> explicit docs checks below (plus rustdoc checks if APIs/examples changed)
- wiki edit -> always include `cargo xtask docs wiki` and `cargo wiki verify`

### Step 3: Run scoped inner-loop checks during active development

```bash
cargo flow
```

Use this when you want low-friction feedback scoped to changed workspace crates/docs.

### Step 4: Run the standard fast path (recommended before commit)

```bash
cargo verify-fast
cargo verify-fast --with-desktop
cargo verify-fast --without-desktop
```

Use this when you want the project's normal fast confidence check without manually choosing each sub-command. Use `--with-desktop` / `--without-desktop` when you need deterministic desktop inclusion behavior.

### Step 5: Run full verification when higher confidence is required

```bash
cargo verify
```

Use this for material behavior changes, pre-merge confidence, or when reviewers expect a full local pass. `cargo verify` now also includes the blocking `ci-headless` Cargo-managed E2E validation stage for the canonical soft-neumorphic browser workflow.

### Step 6: Run explicit docs validation when docs/wiki are part of the change

```bash
cargo wiki status
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

`cargo xtask docs all` validates repo-native docs by default. Add `cargo xtask docs all --with-wiki` or run `cargo xtask docs wiki` when you want isolated/staged wiki diagnostics.

Add targeted docs checks when needed:

- Mermaid changed -> `cargo xtask docs mermaid`
- OpenAPI changed -> `cargo xtask docs openapi`
- audit artifact needed -> `cargo xtask docs audit-report --output .artifacts/docs-audit.json`

### Step 7: Run granular Rust checks when you need targeted triage

```bash
cargo check --workspace
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets
```

Use these when you need to isolate a failing sub-step or confirm a specific category of correctness/style checks.

### Step 8: Run prototype/web checks when your change affects the browser app

```bash
cargo web-check
cargo web-build
cargo dev build
```

Use these when your change touches the web build, WASM integration, or browser-facing runtime behavior.

### Step 9: Run focused Playwright UI feedback validation when the change affects interface behavior

```bash
cargo e2e doctor
cargo e2e run --profile local-dev --scenario ui.neumorphic.layout --slice shell.soft-neumorphic.default --no-diff
cargo e2e inspect --run <run-id>
cargo e2e promote --profile local-dev --scenario ui.neumorphic.layout --slice shell.soft-neumorphic.default --source-run <run-id>
cargo e2e run --profile ci-headless --scenario ui.neumorphic.layout --slice shell.soft-neumorphic.default
```

Use this when the change affects layout, interaction, responsive behavior, or visual design and you need deterministic scene-seeded screenshots plus DOM/accessibility/layout/style/timing evidence.

### Step 10: Triage failures to the right subsystem

Use this quick map:

- `cargo xtask docs wiki` failure -> wiki structure/navigation requirements drifted (including required tutorial/how-to template headings)
- `cargo xtask docs all` failure -> docs contracts/frontmatter/links/SOP/OpenAPI/Mermaid validation
- `cargo doc` / doctest failure -> stale `rustdoc`, broken intra-doc links, or example issues
- `verify-fast` / `verify` failure -> inspect the first failing sub-step and rerun the targeted command

## Validation

Confirm completion using the checks that match your selected path:

1. Selected commands exit with code `0`.
   - Expected result: no failing sub-steps in the path you chose (`verify-fast`, `verify`, or explicit checks).
2. If you ran docs commands, `cargo xtask docs all` reports success (and `cargo xtask docs wiki` also reports success when run as an isolated check).
   - Expected result: `xtask` prints `OK`.
3. If you ran rustdoc validation, `cargo doc --workspace --no-deps` and `cargo test --workspace --doc` complete successfully.
   - Expected result: no fatal rustdoc errors or doctest failures.
4. If you ran web checks, the web build commands complete successfully.
   - Expected result: `cargo web-check` / `cargo web-build` / `cargo dev build` exit with code `0`.
5. If you ran the Playwright UI feedback workflow, the run manifest clearly reports pass/fail status and relevant artifact paths.
   - Expected result: `cargo e2e inspect --run <run-id>` prints the final manifest path and the scenario/slice summary.
6. You can state which path you ran and why.
   - Expected result: a concise note such as "docs-only change -> ran `cargo wiki status`, `cargo xtask docs all --with-wiki`, rustdoc build/doctests`."

## Next Steps

- If you are preparing a docs-inclusive PR: [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
- If you are doing performance work: [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- If you need exact command catalog details: [Reference: Commands and Verification](Reference-Commands-and-Verification)
- If you are validating a design iteration: [Reference: Commands and Verification](Reference-Commands-and-Verification)
- For the rationale behind docs workflow strictness: [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)
