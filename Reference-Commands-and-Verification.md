# Reference: Commands and Verification

This page is the neutral command catalog for local development, verification, performance engineering, and documentation workflows.

## Preferred Top-Level Entry Points

The repository standardizes common workflows with Cargo aliases in `.cargo/config.toml` and Rust `xtask` commands.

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
cargo verify-fast
cargo verify
cargo docs-check
cargo docs-audit
cargo perf doctor
cargo perf check
cargo perf bench
cargo perf baseline <name>
cargo perf compare <name>
```

## Documentation Validation Commands

```bash
git submodule update --init --recursive
cargo xtask docs wiki
cargo xtask docs all
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

### Targeted docs checks

```bash
cargo xtask docs structure
cargo xtask docs frontmatter
cargo xtask docs sop
cargo xtask docs links
cargo xtask docs mermaid
cargo xtask docs openapi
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
cargo perf flamegraph --bench <bench_name>
cargo perf heaptrack -- cargo bench --workspace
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

## When to Use Which Entry Point

| Goal | Command |
| --- | --- |
| Quick confidence before commit | `cargo verify-fast` |
| Full project verification | `cargo verify` |
| Docs-focused change | `cargo xtask docs all` + rustdoc commands |
| Wiki structure sanity | `cargo xtask docs wiki` |
| Prototype compile validation | `cargo web-check` |
| Build static bundle | `cargo web-build` or `cargo dev build` |
| Performance preflight + benchmark compile check | `cargo perf check` |
| Benchmark run / baseline compare | `cargo perf bench` / `cargo perf baseline` / `cargo perf compare` |
| CPU/memory profiling | `cargo perf flamegraph` / `cargo perf heaptrack` |

## Canonical Detailed Reference

For the repo-native version-controlled command reference, see:

- [`docs/reference/project-command-entrypoints.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/project-command-entrypoints.md)
- [`docs/reference/performance-engineering-and-benchmarking.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/performance-engineering-and-benchmarking.md)

Use this wiki page as the hub-level reference and quick index.
