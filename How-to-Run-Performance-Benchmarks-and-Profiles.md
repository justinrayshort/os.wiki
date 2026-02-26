# How to Run Performance Benchmarks and Profiles

This guide shows how to run the standardized local performance workflow for benchmarking, profiling, and regression validation.

## When to Use This Guide

Use this guide when you are:

- optimizing a hot path in a Rust crate
- investigating a performance regression
- validating that a refactor did not slow critical workloads
- collecting benchmark/profile evidence for a PR review

For rationale and policy, see [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy) and [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines).

## 1. Verify Tooling Availability

```bash
cargo perf doctor
```

Success looks like:

- `cargo` is `ok`
- optional tools (`cargo flamegraph`, `perf`, `heaptrack`) are reported as `ok` or `missing` with install hints

## 2. Run Correctness + Benchmark Preflight

```bash
cargo perf check
```

This runs:

- workspace tests
- all-features tests
- doctests
- benchmark target compilation (`cargo bench --workspace --no-run`)

Stop here and fix failures before profiling or benchmarking.

## 3. Run Benchmarks (Baseline First)

If the target bench uses Criterion, capture a named baseline before making changes:

```bash
cargo perf baseline local-main -p desktop_runtime
```

Then make your code change and compare against the same baseline:

```bash
cargo perf compare local-main -p desktop_runtime
```

If you only need a normal benchmark run:

```bash
cargo perf bench
```

Notes:

- `cargo perf baseline` / `cargo perf compare` automatically append Criterion baseline flags.
- Do not add your own `--` separator to those commands.

## 4. Capture a CPU Flamegraph

Example for a benchmark target:

```bash
cargo perf flamegraph --bench <bench_name>
```

If you do not pass `-o/--output`, the command writes a default SVG to `.artifacts/perf/flamegraphs/`.

If you need a custom output path:

```bash
cargo perf flamegraph --bench <bench_name> --output .artifacts/perf/flamegraphs/runtime.svg
```

## 5. Collect Lower-Level Linux CPU Counters (Optional)

When running on Linux with `perf`:

```bash
perf stat cargo bench --workspace
perf record --call-graph dwarf cargo bench --workspace
perf report
```

Use this when flamegraphs are not enough (for example instruction/cache/branch behavior or lower-level call-graph analysis).

## 6. Capture Heap Profile (Optional)

Default heaptrack run (wraps `cargo bench --workspace`):

```bash
cargo perf heaptrack
```

Custom command (recommended for focused workloads):

```bash
cargo perf heaptrack -- cargo test -p desktop_runtime reducer_hot_path -- --nocapture
```

## 7. Validate After Optimization

Re-run preflight and the benchmark comparison:

```bash
cargo perf check
cargo perf compare local-main -p desktop_runtime
```

If the affected surface is WASM/browser-specific, also run the relevant browser-facing checks (for example `cargo web-check`) and collect browser timing marks/measurements for the target scenario.

## 8. Record Results in the PR

Include:

- exact commands run
- baseline name
- before/after benchmark deltas
- profile evidence summary (CPU and/or memory hotspots)
- correctness checks passed
- tradeoffs accepted (if any)

## Common Failure Modes

- Noisy benchmark results due to background load or changing environment
- Optimizing a function that is not on the critical path
- Using microbench improvements as proof of scenario-level improvement without integration checks
- Skipping post-change correctness validation
- Comparing results from different toolchains/browsers without noting the environment change

## Related Pages

- [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
