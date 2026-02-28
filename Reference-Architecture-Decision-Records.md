# Reference: Architecture Decision Records (ADR)

This page is the wiki registry for formal architecture decisions. ADR source files are maintained in the main repository under `docs/adr/` and linked here for discoverability and review routing.

## Canonical Source

- Directory (repo): [`docs/adr/`](https://github.com/justinrayshort/os/tree/main/docs/adr)
- Template: [`docs/adr/ADR-0000-template.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0000-template.md)

## ADR Register (Current)

| ADR | Status | Scope | Summary | Canonical source |
| --- | --- | --- | --- | --- |
| ADR-0001 | Accepted | Documentation architecture | Adopts the documentation system (Diataxis + docs-as-code + governance validation). | [`docs/adr/ADR-0001-documentation-system-adoption.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0001-documentation-system-adoption.md) |
| ADR-0002 | Proposed (frontmatter `draft`) | Platform / host boundary | Defines a unified browser host abstraction (`platform_host` / planned `platform_host_web`) with staged migration and compatibility invariants. | [`docs/adr/ADR-0002-browser-host-abstraction-layer.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0002-browser-host-abstraction-layer.md) |
| ADR-0003 | Proposed (frontmatter `draft`) | Desktop architecture / distribution | Defines the staged migration to a Tauri v2 command-based desktop host architecture while preserving shared runtime/app crates and host contracts. | [`docs/adr/ADR-0003-tauri-v2-desktop-architecture-migration.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0003-tauri-v2-desktop-architecture-migration.md) |
| ADR-0004 | Accepted | Desktop app platform contract | Defines the unified desktop app platform contract v2: canonical app IDs, manifest-backed descriptors, injected app services, bounded IPC, and capability/policy enforcement boundaries. | [`docs/adr/ADR-0004-unified-desktop-app-platform-contract-v2.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0004-unified-desktop-app-platform-contract-v2.md) |
| ADR-0000 | Template | Process support | Template for new ADRs. Not a decision. | [`docs/adr/ADR-0000-template.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0000-template.md) |

## ADR-0002: Unified Browser Host Abstraction Layer (Key Reference Notes)

Use ADR-0002 when reviewing or proposing changes in these areas:

- browser API integration placement
- storage/cache/filesystem boundary changes
- migration work touching `platform_host`, `platform_host_web`, `desktop_tauri`, or runtime effect execution
- compatibility assumptions around persisted data keys/namespaces

Key constraints recorded there include preserving:

- IndexedDB database `retrodesk_os`
- stores `app_state`, `vfs_nodes`, `fs_config`
- stable namespace strings such as `system.desktop` and `app.notepad`

## ADR-0003: Tauri v2 Desktop Architecture Migration (Key Reference Notes)

Use ADR-0003 when reviewing or proposing changes in these areas:

- Tauri command boundary design and IPC payload contracts
- desktop packaging/distribution build pipeline changes
- host adapter selection between browser and desktop targets
- filesystem scoping, capability files, and command security hardening
- cross-platform desktop verification strategy (macOS/Windows/Linux)

ADR-0003 requires that:

- `platform_host` remains the typed source of truth for host-domain contracts
- reducer semantics remain independent of direct Tauri command implementations
- filesystem commands enforce explicit root scoping and traversal protection
- browser and desktop distributions continue sharing the same runtime/app crates

## ADR-0004: Unified Desktop App Platform Contract v2 (Key Reference Notes)

Use ADR-0004 when reviewing or proposing changes in these areas:

- app registration/discovery contracts and manifest schema updates
- app-facing runtime service boundaries and lifecycle/inbox integration
- canonical app ID and deep-link identity behavior
- capability declarations, policy evaluation, and privileged allowlist scope
- IPC envelope schema and request/reply correlation expectations

## When to Add a New ADR

Create or update an ADR when a change affects:

- crate boundaries or ownership boundaries
- persistence schema compatibility or migration policy
- platform capability strategy (permissions, browser APIs, fallback policy)
- operational governance contracts with long-term impact

Then update this registry and any impacted explanation pages.

## Related Pages

- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
