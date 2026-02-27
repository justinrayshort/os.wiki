# How to Run Performance Benchmarks and Profiles

## Outcome

You will run the project's standardized local performance workflow, including tooling checks, correctness preflight, benchmark execution, and optional CPU/memory profiling, and you will produce reviewable evidence for a performance-related change.

Observable outcome:

- performance tooling availability is verified (`cargo perf doctor`)
- local compiler caching status is visible (`sccache` + `RUSTC_WRAPPER` in doctor output)
- correctness preflight succeeds before optimization benchmarking (`cargo perf check`)
- a benchmark run or baseline/compare result is produced
- optional profiling artifacts (flamegraph/heaptrack/perf output) are collected when needed
- you can summarize commands run and measured outcomes for a PR

## Entry Criteria

### Prior Knowledge

- basic Cargo command usage
- ability to identify the crate/workload you want to measure
- recommended: read [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)

### Environment Setup

- terminal opened at the repository root (`/Users/justinshort/os`)
- a reproducible local environment with minimal background noise (when possible)
- target workload/benchmark name identified if you plan to use flamegraphs or focused runs

### Dependencies

- Rust toolchain installed
- project perf aliases/xtask commands available (`cargo perf ...`)
- optional tools depending on task (`cargo flamegraph`, `perf`, `heaptrack`) for deeper profiling

## Procedure

### Step 1: Verify tooling availability

```bash
cargo perf doctor
```

Use the output to confirm core tools are available, identify missing optional profilers, and verify local compiler-cache status.

Optional local compiler-cache setup:

```bash
source scripts/dev/setup-sccache.sh
sccache --show-stats
```

### Step 2: Run correctness + benchmark preflight

```bash
cargo perf check
```

This runs correctness-oriented checks and benchmark target compilation. Do not benchmark or profile optimization changes until this step passes.

### Step 3: Run benchmarks (baseline-first when comparing changes)

Capture a named baseline before making changes when using Criterion-compatible benchmarks:

```bash
cargo perf baseline local-main -p desktop_runtime
```

After your code change, compare against the same baseline:

```bash
cargo perf compare local-main -p desktop_runtime
```

If you only need a standard benchmark run:

```bash
cargo perf bench
```

If your task is feedback-loop optimization (not runtime throughput), capture a development-loop baseline report:

```bash
cargo perf dev-loop-baseline --output .artifacts/perf/reports/dev-loop-baseline.json
```

Notes:

- `cargo perf baseline` / `cargo perf compare` append Criterion baseline flags automatically.
- Do not add your own `--` separator to those commands.

### Step 4: Capture a CPU flamegraph (optional)

Example for a benchmark target:

```bash
cargo perf flamegraph --bench <bench_name>
```

Default output is written under `.artifacts/perf/flamegraphs/` unless you pass a custom output path.

Custom output example:

```bash
cargo perf flamegraph --bench <bench_name> --output .artifacts/perf/flamegraphs/runtime.svg
```

### Step 5: Collect lower-level Linux CPU counters (optional, Linux)

When running on Linux with `perf`:

```bash
perf stat cargo bench --workspace
perf record --call-graph dwarf cargo bench --workspace
perf report
```

Use this when you need instruction/cache/branch counter data or lower-level call-graph analysis beyond flamegraphs.

### Step 6: Capture heap profile (optional)

Default heaptrack run:

```bash
cargo perf heaptrack
```

Focused custom command example:

```bash
cargo perf heaptrack -- cargo test -p desktop_runtime reducer_hot_path -- --nocapture
```

### Step 7: Re-validate after optimization changes

Re-run correctness preflight and benchmark comparison (or equivalent benchmark command):

```bash
cargo perf check
cargo perf compare local-main -p desktop_runtime
```

If the affected surface is WASM/browser-specific, also run relevant browser-facing validation (for example `cargo web-check`) and collect scenario-level evidence.

### Step 8: Record the performance evidence for review

Capture all of the following in your PR notes or review summary:

- exact commands run
- baseline name (if used)
- before/after benchmark deltas
- hotspot summary from profiler output (CPU and/or memory)
- correctness checks passed
- tradeoffs accepted (complexity, readability, portability)

## Validation

Confirm the workflow is complete with concrete evidence:

1. `cargo perf doctor` exits with code `0`.
   - Expected result: tool availability report is printed; optional tools may be marked missing with hints.
2. `cargo perf check` exits with code `0` before benchmarking/profiling.
   - Expected result: correctness and benchmark preflight complete successfully.
3. At least one benchmark result is produced.
   - Expected result: `cargo perf bench`, `cargo perf baseline`, `cargo perf compare`, or `cargo perf dev-loop-baseline` produces benchmark/comparison/baseline output artifacts.
4. If profiling was required, at least one profiler artifact/report is produced.
   - Expected result: flamegraph SVG under `.artifacts/perf/flamegraphs/`, heaptrack output, or `perf report` session data.
5. Post-change validation is re-run for optimization work.
   - Expected result: a second `cargo perf check` and a comparison/benchmark command complete successfully after the change.
6. A review-ready result summary exists.
   - Expected result: you can provide command list + benchmark deltas + hotspot summary + tradeoffs.

## Next Steps

- Look up baseline and artifact conventions: [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- Revisit the rationale for this workflow: [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
- If the change is part of a larger PR, run broader checks: [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- For command variants and related entry points: [Reference: Commands and Verification](Reference-Commands-and-Verification)
