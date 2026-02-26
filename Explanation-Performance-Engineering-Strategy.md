# Explanation: Performance Engineering Strategy

This page explains why the project uses a disciplined performance engineering process instead of ad-hoc optimization.

## Why a Strategy Is Needed

The workspace spans reducer-heavy UI state transitions, storage/persistence boundaries, browser/WASM execution, and multiple app crates. Performance regressions can come from:

- unnecessary allocations in hot reducer or serialization paths
- contention or scheduling effects in async/concurrency flows
- I/O boundary amplification (retries, payload growth, repeated persistence)
- browser/WASM startup and mount costs that do not appear in native microbenchmarks

Without a repeatable process, optimizations tend to be speculative and can degrade correctness or maintainability while producing little measurable benefit.

## Core Principles

1. Measure first, then optimize.
2. Keep correctness checks coupled to performance work.
3. Use statistical benchmarking (Criterion) for regression detection.
4. Use profilers (CPU/memory) to identify hotspots before changing code.
5. Treat tradeoffs explicitly (readability, maintainability, portability).
6. Re-run measurements after changes and compare to a baseline.

## Why `cargo xtask perf` / `cargo perf`

The project already standardizes developer workflows through Rust-native `xtask` commands. Extending that pattern to performance work provides:

- stable entrypoints for local contributors
- a consistent artifact location (`.artifacts/perf/`)
- repeatable command usage that can be copied into PRs and optional benchmark environments
- a single place to evolve workflow defaults without rewriting docs in many places

## Benchmarking vs Profiling (Different Jobs)

- Benchmarks answer: "Did performance get better or worse, and by how much?"
- Profilers answer: "Where is the time or memory going?"

The strategy requires both because benchmark-only optimization can miss root causes, and profiler-only optimization can produce changes that are not actually measurable at the user-facing workload level.

## Why Correctness Is in the Performance Loop

Performance work often touches low-level logic, caching, batching, state transitions, or concurrency. Those changes can create subtle regressions.

For that reason, `cargo perf check` runs:

- workspace tests
- all-features tests
- doctests
- benchmark target compilation (`cargo bench --no-run`)

This keeps performance iteration anchored to functional behavior instead of treating benchmarks as a separate discipline.

## Controlled Benchmark Environments (Optional)

Local runs are required and useful, but noise can hide small regressions. The strategy supports optional controlled environments (dedicated machine/manual benchmark runner) for tighter regression thresholds.

Important point: controlled benchmarking is an extension of the same commands and artifacts, not a separate process.

## Tradeoffs and Review Quality

The strategy intentionally does not optimize for benchmark numbers alone. Reviewers should ask:

- Is the measured improvement on a critical path?
- Is the code now materially harder to maintain?
- Did portability or platform behavior change?
- Was the benchmark/profile workload realistic?
- Were concurrency, I/O, and WASM impacts considered where relevant?

When the answer includes tradeoffs, they should be written down in the PR and reflected in docs/wiki pages if project guidance changed.

## Related Reference and Procedure Pages

- [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
