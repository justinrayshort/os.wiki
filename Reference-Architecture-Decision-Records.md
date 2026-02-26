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
| ADR-0000 | Template | Process support | Template for new ADRs. Not a decision. | [`docs/adr/ADR-0000-template.md`](https://github.com/justinrayshort/os/blob/main/docs/adr/ADR-0000-template.md) |

## ADR-0002: Unified Browser Host Abstraction Layer (Key Reference Notes)

Use ADR-0002 when reviewing or proposing changes in these areas:

- browser API integration placement
- storage/cache/filesystem boundary changes
- migration work touching `platform_host`, `platform_storage`, or runtime effect execution
- compatibility assumptions around persisted data keys/namespaces

Key constraints recorded there include preserving:

- IndexedDB database `retrodesk_os`
- stores `app_state`, `vfs_nodes`, `fs_config`
- stable namespace strings such as `system.desktop` and `app.notepad`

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
