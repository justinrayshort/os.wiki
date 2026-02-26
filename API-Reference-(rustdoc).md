# Reference

This is the reference entry point for the project. Reference pages are neutral, structured, and architecture-aligned.

## Reference Scope

This category includes:

- API reference access (`rustdoc`)
- architecture maps and system diagrams
- architecture decision record (ADR) registry
- operational runbook and SOP registry
- command and verification reference
- design/support artifact indexes (OpenAPI, Mermaid, docs assets)

## API Reference (rustdoc)

The authoritative Rust API reference is generated from source comments.

### Generate locally

```bash
cargo doc --workspace --no-deps
cargo test --workspace --doc
```

Open `target/doc/index.html` locally.

### Key crates to start with

- `site` (web entrypoints and deep-link parsing)
- `desktop_runtime` (state, reducer, effects, shell components)
- `platform_host` (typed host contracts and shared models)
- `platform_storage` (browser storage/cache/explorer implementation facade)

## Project Reference Pages

- [Reference: System Architecture Map](Reference-System-Architecture-Map)
- [Reference: System Diagrams](Reference-System-Diagrams)
- [Reference: Architecture Decision Records (ADR)](Reference-Architecture-Decision-Records)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)
- [Reference: Performance Engineering and Baselines](Reference-Performance-Engineering-and-Baselines)
- [Reference: Commands and Verification](Reference-Commands-and-Verification)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
- [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry)

## Canonical Artifact Storage (Source of Truth by Type)

| Artifact type | Canonical storage | Access from wiki |
| --- | --- | --- |
| Rust API signatures and item docs | `rustdoc` generated from code comments | this page + crate references |
| ADRs | `docs/adr/*.md` | [ADR Register](Reference-Architecture-Decision-Records) |
| SOPs / runbooks | `docs/sop/*.md` | [Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs) |
| Commands and workflow contracts | `docs/reference/*.md`, `README.md`, `AGENTS.md` | [Commands and Verification](Reference-Commands-and-Verification) |
| Diagrams / design assets | `docs/assets/*`, Mermaid pages, OpenAPI specs | [Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts) |

## Related Pages

- [Home](Home)
- [System Architecture Overview (Explanation)](Explanation-System-Architecture-Overview)
- [Contributing Standards](Contributing-to-Docs)
