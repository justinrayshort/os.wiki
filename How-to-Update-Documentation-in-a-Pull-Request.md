# How to Update Documentation in a Pull Request

## Outcome

You will prepare a pull request that includes the required documentation updates for the change (wiki, `rustdoc`, and/or `docs/` artifacts), validate those updates locally, and stage wiki submodule changes correctly when applicable.

Observable outcome:

- affected documentation surfaces are correctly identified from the change scope
- required wiki indexes/registries are updated when formal artifacts change
- docs and rustdoc validation commands pass for the relevant surfaces
- wiki edits (if any) are handled through the submodule workflow

## Entry Criteria

### Prior Knowledge

- basic git and pull request workflow
- ability to describe the code/process/architecture change you made
- recommended: [Tutorial: First Documentation Change](Tutorial-First-Documentation-Change)
- recommended: [Contributing Standards (Code + Docs + Wiki)](Contributing-to-Docs)

### Environment Setup

- terminal opened at the repository root (`/Users/justinshort/os`)
- local branch contains (or will contain) the code/process/docs change
- wiki submodule initialized and available locally

### Dependencies

- Rust toolchain installed (for docs/rustdoc validation)
- git submodule access for `wiki/`
- ability to run local validation commands listed below

## Procedure

### Step 1: Classify the change surface

Use this routing table to determine which documentation surfaces must be updated:

| If you changed... | Update... |
| --- | --- |
| Public Rust APIs or semantics | `rustdoc` comments + doctests |
| User/developer workflows | wiki tutorials/how-to guides |
| Architecture or system boundaries | wiki explanations + ADR in `docs/adr/*` |
| Operational procedures / governance | SOP/reference docs in `docs/` + wiki runbook/reference indexes |
| Diagrams/specs/assets | source files in `docs/assets/*` or `docs/reference/openapi/*` + wiki artifact index |

### Step 2: Refresh the wiki submodule and inspect state

```bash
cargo wiki status
git -C wiki fetch origin
```

If the submodule is missing locally and you are not already carrying wiki edits, initialize it first:

```bash
cargo wiki sync
```

If the wiki checkout is on a local branch:

```bash
git -C wiki pull --ff-only
```

If detached, switch to a local tracking branch before committing wiki changes.

### Step 3: Make documentation updates in the correct places

Typical combinations:

- API change -> `rustdoc` comments + wiki how-to/explanation + maybe ADR
- runtime behavior change -> wiki tutorial/how-to + reference map/diagrams (if facts changed)
- process/governance change -> `docs/sop/*` or `docs/reference/*` + wiki runbook/reference pages

Keep the wiki focused on reader navigation, learning flow, task guides, explanations, and reference indexes; keep canonical formal artifacts in `docs/`.

### Step 4: Update wiki registries/indexes when formal artifacts changed

If you add or materially change a formal artifact, update the matching wiki index page:

- ADRs -> [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- SOPs / runbooks -> [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- diagrams/specs/assets -> [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
- inventory/navigation changes -> [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

### Step 5: Run validation

Minimum docs validation:

```bash
cargo xtask docs wiki
cargo xtask docs all
```

When `rustdoc` changed:

```bash
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

When behavior changed, run the relevant code verification path (see [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)).

### Step 6: Commit in the correct order when wiki content changed

1. Commit wiki page edits inside `wiki/`.
2. Return to the main repository and stage `wiki/` (submodule pointer).
3. Commit code/docs changes and the updated submodule pointer together (or in logically grouped commits in the same PR).

### Step 7: Capture validation and documentation coverage in the PR description

Record:

- what changed in code/process/docs
- which documentation surfaces were updated
- commands run (and pass/fail status)
- any checks intentionally skipped and why

## Validation

Confirm the PR is documentation-complete only when these are true:

1. Documentation surface classification matches the actual change.
   - Expected result: required wiki/`rustdoc`/`docs/` surfaces are updated or explicitly N/A.
2. Required wiki registries/indexes are updated for formal artifact changes.
   - Expected result: relevant reference index pages include the new/changed artifact entries.
3. `cargo xtask docs wiki` and `cargo xtask docs all` exit with code `0`.
   - Expected result: `xtask` prints `OK` for each command.
4. `cargo doc --workspace --no-deps` and `cargo test --workspace --doc` pass when API docs changed.
   - Expected result: no rustdoc build failures or doctest failures.
5. Wiki submodule workflow is reflected correctly when wiki content changed.
   - Expected result: wiki changes are committed in `wiki/`, and the main repo shows the `wiki` submodule pointer update.
6. PR description or review notes include documentation coverage and validation results.
   - Expected result: reviewers can verify docs completeness without guessing.

## Next Steps

- Review the governing rules and expectations: [Contributing Standards (Code + Docs + Wiki)](Contributing-to-Docs)
- Run broader local verification for the full change: [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- Revisit the documentation system rationale: [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)
- Check canonical artifact locations and indexes: [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)
