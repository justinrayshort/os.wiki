# Reference: Performance Engineering and Baselines

This page is the wiki-level reference for performance engineering workflows, measurement expectations, and baseline/regression interpretation.

Canonical repo sources:

- [`docs/reference/performance-engineering-and-benchmarking.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/performance-engineering-and-benchmarking.md)
- [`docs/sop/performance-engineering-sop.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/performance-engineering-sop.md)

## Standard Entry Points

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

## What `cargo perf check` Validates

- `cargo test --workspace --lib --tests`
- `cargo test --workspace --all-features --lib --tests`
- `cargo test --workspace --doc`
- `cargo bench --workspace --no-run`

Use it before and after performance-sensitive changes.

## Tooling Matrix

| Goal | Primary tool | Optional supporting tool(s) | Standard entry point |
| --- | --- | --- | --- |
| Statistical benchmark comparison | `criterion` + `cargo bench` | controlled benchmark host | `cargo perf baseline/compare` |
| Generic benchmark execution | `cargo bench` | `criterion` (when benches use it) | `cargo perf bench` |
| Developer feedback-loop timing snapshot | `xtask` baseline bundle | local sccache | `cargo perf dev-loop-baseline` |
| CPU hotspot discovery | `cargo flamegraph` | `perf record/report/stat` | `cargo perf flamegraph` |
| Memory allocation/heap growth analysis | `heaptrack` | platform-specific profilers | `cargo perf heaptrack` |
| Fine-grained timing/instrumentation | built-in timers/tracing | browser User Timing APIs (WASM) | workload-specific code/tests |

## Baseline and Regression Threshold Defaults

These are default review thresholds. Workload-specific benches may define stricter thresholds after noise is characterized.

| Metric | Investigate | Blocking (unless justified) |
| --- | --- | --- |
| Runtime/throughput regression on critical Criterion bench | `>= 5%` | `> 10%` |
| Peak memory / heap growth increase on critical workload | `>= 10%` | `>= 20%` |
| Tail latency (p95/p99) regression in concurrency-sensitive workload | any material increase | reviewer judgment; treat as high risk |
| WASM/browser startup or interaction regression | `>= 5%` (stable env) | `> 10%` on critical workflow |

## Benchmark Coverage Expectations (By Surface)

- Reducers/state transitions (`crates/desktop_runtime`): microbench + invariant tests
- Storage/persistence (`crates/platform_host`, `crates/platform_host_web`, `crates/desktop_tauri`): integration workload tests + memory profiling focus
- Host boundaries (`crates/platform_host*`): integration correctness and latency-sensitive paths
- App crates (`crates/apps/*`): realistic user workflow benches/tests for sustained interactions
- WASM/site startup (`crates/site` + runtime): browser timing/instrumentation and scenario validation
- Concurrency primitives/tasks: stress tests + tail-latency measurements
- I/O boundaries: payload-size and repeated-operation throughput tests/benches

## Artifact Locations

- `.artifacts/perf/`
- `.artifacts/perf/flamegraphs/`
- `.artifacts/perf/reports/`
- `target/criterion/` (Criterion outputs and baselines)

## Compiler Cache and Dependency Hygiene Notes

- `cargo perf doctor` reports `sccache` availability and active `RUSTC_WRAPPER` status.
- Local setup helper: `source scripts/dev/setup-sccache.sh`
- Dependency duplication snapshot command for compile-time analysis:

```bash
cargo tree -d --workspace
```

## Review Requirements for Optimization Changes

PRs for performance-sensitive changes should include:

- measured workload and target metric
- commands run (baseline/profile/compare)
- before/after results
- correctness validation results
- tradeoff notes (readability/maintainability/portability)

## Related Pages

- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
