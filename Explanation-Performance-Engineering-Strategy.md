# Explanation: Performance Engineering Strategy

This page is the fourth step in the explanation sequence. It explains why performance work is treated as a repeatable engineering workflow tied to correctness and documentation, not as isolated optimization experiments.

## Why Performance Needs a System (Not Just Benchmarks)

The project spans reducer-heavy state transitions, browser/WASM execution, persistence boundaries, and multiple app crates. Regressions can come from:

- allocations and cloning in hot runtime/state paths
- serialization or persistence payload growth
- effect scheduling or repeated I/O at the browser boundary
- startup/mount/render costs that do not show up in small unit tests

Because these costs are distributed across layers, performance work requires a workflow that connects measurement, profiling, correctness, and documentation.

## The Performance Workflow Model (Conceptual)

The project's performance strategy follows this loop:

1. Identify the user-visible or benchmark-observed symptom.
2. Establish a baseline measurement.
3. Profile to locate likely hotspots.
4. Implement a targeted change.
5. Re-run correctness checks.
6. Compare against the baseline.
7. Document the measured result and tradeoffs.

This is intentionally conservative. It prevents "optimizations" that merely move work around or degrade maintainability.

## Why `cargo xtask perf` / `cargo perf` Exists

The project extends the same Rust-native workflow pattern used for docs and verification into performance work.

Standardized performance entry points provide:

- a consistent command vocabulary for contributors and reviewers
- repeatable artifact locations (`.artifacts/perf/`)
- fewer one-off shell commands that drift across PRs
- a clear path from lightweight checks to deeper profiling

This is especially important in a WASM/browser-influenced system where measurements and contexts can vary significantly.

## Benchmarking vs Profiling vs Correctness (Different Questions)

- **Benchmarks** answer: "Did the measured behavior improve or regress?"
- **Profilers** answer: "Where is the time or memory going?"
- **Correctness checks** answer: "Did the change preserve behavior and contracts?"

The strategy treats all three as required parts of performance engineering because an improvement in one dimension can hide regressions in another.

## Why Correctness Is in the Performance Loop

Performance changes often touch caching, batching, serialization, reducer logic, or boundary behavior. Those changes can break invariants that are not obvious from benchmark output.

That is why `cargo perf check` includes correctness-oriented preflight checks before deeper optimization work. The command is part of the review discipline, not a convenience wrapper.

## Review Tradeoffs the Project Cares About

Performance changes are evaluated against more than benchmark numbers. Reviewers should ask:

- Is the improvement on a real user path or a representative workload?
- What complexity was introduced to get the result?
- Did the change affect portability, readability, or boundary clarity?
- Were storage/runtime/browser interactions considered where relevant?
- Were docs/reference pages updated if the workflow or interpretation guidance changed?

## Where to Go for Procedures and Exact Commands

- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles) (procedure)
- [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines) (baseline/recordkeeping reference)
- [Reference: Commands and Verification](Reference-Commands-and-Verification) (command catalog)

## Continue the Narrative

Read next: [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)
