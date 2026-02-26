# How to Update Documentation in a Pull Request

Use this procedure when code behavior, architecture, or operational procedures change and the documentation system must be updated in the same review cycle.

## Outcome

A PR that includes the code change and all required documentation updates (`rustdoc`, wiki pages, and formal artifacts in `docs/`) without category drift or broken navigation.

## Preconditions

- you understand what changed and why
- you can identify affected documentation surfaces
- you can run local validation commands

## Step 1: Classify the Change Surface

Use this routing table:

| If you changed... | Update... |
| --- | --- |
| Public Rust APIs or semantics | `rustdoc` comments + doctests |
| User/developer workflows | wiki tutorials/how-to guides |
| Architecture or system boundaries | wiki explanations + ADR in `docs/adr/*` |
| Operational procedures / governance | SOP/reference docs in `docs/` + wiki runbook/reference indexes |
| Diagrams/specs/assets | source files in `docs/assets/*` or `docs/reference/openapi/*` + wiki artifact index |

## Step 2: Refresh the Wiki Submodule

```bash
git submodule sync --recursive
git submodule update --init --recursive
git -C wiki status --short
git -C wiki fetch origin
```

If the wiki checkout is on a local branch:

```bash
git -C wiki pull --ff-only
```

If detached, switch to a local tracking branch before committing.

## Step 3: Make Documentation Updates in the Correct Places

Typical combinations:

- API change: Rust comments + wiki how-to/explanation + maybe ADR
- Runtime behavior change: wiki tutorial/how-to + reference diagrams/architecture map
- Process/governance change: `docs/sop/*` or `docs/reference/*` + wiki runbook/reference pages

Keep the wiki focused on reader navigation and categorized content; keep canonical procedural/decision artifacts in `docs/`.

## Step 4: Update Wiki Registries/Indexes (Required for Formal Artifacts)

If you add or materially change a formal artifact, update the relevant wiki index page:

- ADRs -> [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- SOPs / runbooks -> [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- diagrams/specs/assets -> [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
- overall inventory/navigation changes -> [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

## Step 5: Run Validation

Minimum docs validation:

```bash
cargo xtask docs wiki
cargo xtask docs all
```

When API docs changed:

```bash
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

When behavior changed, run relevant code checks (see [Reference: Commands and Verification](Reference-Commands-and-Verification)).

## Step 6: Commit in the Correct Order (If Wiki Changed)

1. Commit changes inside `wiki/`.
2. Return to the main repo and stage `wiki/` (submodule pointer).
3. Commit code/docs changes and the updated submodule pointer together (or in logically grouped commits within the same PR).

## Failure Handling

- Wiki validation fails: check required pages (`Home`, `_Sidebar`, category indexes, API reference page) and broken navigation labels.
- Docs contract failures: fix `docs/` frontmatter, SOP headings, or link targets.
- Rustdoc failures: fix intra-doc links, warnings, or doctests.
- Missing ADR/SOP update: add the artifact or explicitly document why none is needed.

## Related Pages

- [Contributing Standards](Contributing-to-Docs)
- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
