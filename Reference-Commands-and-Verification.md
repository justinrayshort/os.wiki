# Reference: Commands and Verification

This page is the neutral command catalog for local development, verification, performance engineering, and documentation workflows.

## Preferred Top-Level Entry Points

The repository standardizes common workflows with Cargo aliases in `.cargo/config.toml` and Rust `xtask` commands.

`cargo tauri-dev` / `cargo tauri-build` use `tauri.conf.json` hooks that delegate frontend serve/build work to `cargo dev` (`xtask`), and normalize `NO_COLOR=1` to `NO_COLOR=true` so Trunk-based hooks remain compatible across shells that export numeric `NO_COLOR` values. `cargo dev serve` also auto-adds `--ignore <active-dist-path>` when not explicitly provided so Trunk does not watch-and-rebuild on its own output directory.

### Cargo aliases (preferred)

```bash
cargo dev
cargo dev start
cargo dev status
cargo dev stop
cargo dev restart
cargo dev build
cargo setup-web
cargo web-check
cargo web-build
cargo xtask tauri check
cargo tauri-dev
cargo tauri-build
cargo flow
cargo verify-fast
cargo verify-fast --with-desktop
cargo verify-fast --without-desktop
cargo verify
cargo check-all
cargo test-all
cargo docs-check
cargo docs-audit
cargo perf doctor
cargo perf check
cargo perf bench
cargo perf baseline <name>
cargo perf compare <name>
cargo perf dev-loop-baseline --output .artifacts/perf/reports/dev-loop-baseline.json
```

## Documentation Validation Commands

```bash
git submodule update --init --recursive
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

`cargo xtask docs all` includes wiki validation. Run `cargo xtask docs wiki` separately when you want isolated wiki diagnostics.

### Targeted docs checks

```bash
cargo xtask docs structure
cargo xtask docs frontmatter
cargo xtask docs sop
cargo xtask docs links
cargo xtask docs mermaid
cargo xtask docs openapi
cargo xtask docs app-contract
cargo xtask docs audit-report --output .artifacts/docs-audit.json
```

## Rust Workspace Checks

```bash
cargo check --workspace
cargo test --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets
```

## Performance Benchmarking and Profiling

```bash
cargo perf doctor
cargo perf check
cargo perf bench
cargo perf baseline <name>
cargo perf compare <name>
cargo perf dev-loop-baseline --output .artifacts/perf/reports/dev-loop-baseline.json
cargo perf flamegraph --bench <bench_name>
cargo perf heaptrack -- cargo bench --workspace
```

Optional local compiler cache setup:

```bash
source scripts/dev/setup-sccache.sh
sccache --show-stats
```

Optional Linux low-level CPU profiling:

```bash
perf stat cargo bench --workspace
perf record --call-graph dwarf cargo bench --workspace
perf report
```

## Convenience `make` Targets (Compatibility Layer)

The root `Makefile` mirrors common workflows and delegates to Cargo aliases / `xtask` docs commands.

Examples:

```bash
make flow
make verify-fast
make verify
make wiki-init
make rustdoc-check
make docs-check
make docs-audit
make perf-check
make perf-bench
make proto-check
make proto-build
make proto-serve
```

## Local Browser Automation (Playwright CLI)

For quick UI smoke checks and browser automation from the terminal, use the Codex Playwright CLI wrapper locally.

### Entry points

```bash
pwc                    # wrapper function -> "$PWCLI"
pwo https://example.com  # Chrome open helper with repo config
```

### Local config + smoke test loop

This repo supports a machine-local Playwright CLI config at `.playwright/cli.config.json` (ignored from version control). The current local setup uses:

- Chrome (user-local app install under `~/Applications`)
- headed mode (`headless: false`)
- fixed viewport (`1440x900`)

Quick smoke test:

```bash
export PLAYWRIGHT_CLI_SESSION=t1
cd /path/to/os
pwc open https://example.com
pwc snapshot
pwc eval "window.innerWidth + \"x\" + window.innerHeight"   # expect "1440x900"
pwc close
```

Notes:

- `pwc open` auto-loads `.playwright/cli.config.json` when run from the repo root.
- `pwo` passes `--config` explicitly and can be run from outside the repo.
- Keep `PLAYWRIGHT_CLI_SESSION` short (`t1`, `ui1`) to avoid socket path length issues on macOS.

## When to Use Which Entry Point

| Goal | Command |
| --- | --- |
| Fast inner-loop feedback on changed crates/docs | `cargo flow` |
| Quick confidence before commit | `cargo verify-fast` (`--with-desktop` / `--without-desktop` to override desktop auto-detection) |
| Full project verification | `cargo verify` |
| Docs-focused change | `cargo xtask docs all` + rustdoc commands |
| Wiki structure sanity (isolated) | `cargo xtask docs wiki` |
| Prototype compile validation | `cargo web-check` |
| Build static bundle | `cargo web-build` or `cargo dev build` |
| Run desktop Tauri shell (dev/build) | `cargo tauri-dev` / `cargo tauri-build` |
| Performance preflight + benchmark compile check | `cargo perf check` |
| Benchmark run / baseline compare | `cargo perf bench` / `cargo perf baseline` / `cargo perf compare` |
| CPU/memory profiling | `cargo perf flamegraph` / `cargo perf heaptrack` |

## Canonical Detailed Reference

For the repo-native version-controlled command reference, see:

- [`docs/reference/project-command-entrypoints.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/project-command-entrypoints.md)
- [`docs/reference/performance-engineering-and-benchmarking.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/performance-engineering-and-benchmarking.md)

Use this wiki page as the hub-level reference and quick index.
