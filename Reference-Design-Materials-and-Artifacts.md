# Reference: Design Materials and Artifacts

This page indexes source-controlled design and supporting artifacts used to understand and maintain the system.

## Artifact Categories

- architecture decisions (ADRs)
- operational procedures (SOPs)
- diagrams (Mermaid sources and rendered wiki diagrams)
- interface/spec artifacts (OpenAPI)
- UI design-system references (shell tokens, iconography, theming guidance)
- documentation contracts and governance references

## Diagrams (Source Assets)

Repo-native diagram sources:

- [`docs/assets/diagrams/documentation-change-flow.mmd`](https://github.com/justinrayshort/os/blob/main/docs/assets/diagrams/documentation-change-flow.mmd)

Wiki-hosted diagrams (reference renderings and additional architecture views):

- [Reference: System Diagrams](Reference-System-Diagrams)

## OpenAPI Artifacts

- Directory: [`docs/reference/openapi/`](https://github.com/justinrayshort/os/tree/main/docs/reference/openapi)
- Current spec: [`docs/reference/openapi/site-api.openapi.yaml`](https://github.com/justinrayshort/os/blob/main/docs/reference/openapi/site-api.openapi.yaml)
- README: [`docs/reference/openapi/README.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/openapi/README.md)

## UI Design System Artifacts

- Shell neumorphic design-system reference: [`docs/reference/desktop-shell-neumorphic-design-system.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/desktop-shell-neumorphic-design-system.md)
- Formal shared component-library reference: [`docs/reference/system-ui-component-library.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/system-ui-component-library.md)
- Guided-flow/disclosure and shared shell/app primitive sources: [`crates/system_ui/src/primitives/mod.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/primitives/mod.rs), [`crates/system_ui/src/primitives/shell.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/primitives/shell.rs), [`crates/system_ui/src/primitives/data_display.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/primitives/data_display.rs), [`crates/system_ui/src/primitives/controls.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/primitives/controls.rs)
- Production neumorphic control additions now covered in the shared library: segmented controls, icon buttons, switches, circular progress, and showcase-ready knob dials
- Shared built-in app UI primitive contract and token-driven shell styling: [`crates/site/src/theme_shell/00-foundations.css`](https://github.com/justinrayshort/os/blob/main/crates/site/src/theme_shell/00-foundations.css), [`crates/site/src/theme_shell/01-primitives.css`](https://github.com/justinrayshort/os/blob/main/crates/site/src/theme_shell/01-primitives.css), [`crates/site/src/theme_shell/30-theme-modern-adaptive.css`](https://github.com/justinrayshort/os/blob/main/crates/site/src/theme_shell/30-theme-modern-adaptive.css), [`crates/site/src/theme_shell/34-theme-soft-neumorphic.css`](https://github.com/justinrayshort/os/blob/main/crates/site/src/theme_shell/34-theme-soft-neumorphic.css)
- Built-in validation/demo surface for the shared kit: [`crates/apps/ui_showcase/src/lib.rs`](https://github.com/justinrayshort/os/blob/main/crates/apps/ui_showcase/src/lib.rs), [`crates/apps/ui_showcase/app.manifest.toml`](https://github.com/justinrayshort/os/blob/main/crates/apps/ui_showcase/app.manifest.toml)
- Terminal structured-command and transcript contract reference: [`docs/reference/system-terminal-command-interface.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/system-terminal-command-interface.md), [`crates/system_shell_contract/src/lib.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_shell_contract/src/lib.rs), [`crates/system_shell/src/lib.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_shell/src/lib.rs), [`crates/desktop_runtime/src/shell.rs`](https://github.com/justinrayshort/os/blob/main/crates/desktop_runtime/src/shell.rs), [`crates/apps/terminal/src/lib.rs`](https://github.com/justinrayshort/os/blob/main/crates/apps/terminal/src/lib.rs)
- Shell HIG + neumorphic conformance checklist (objective status + acceptance criteria): [`docs/reference/desktop-shell-hig-neumorphic-conformance-checklist.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/desktop-shell-hig-neumorphic-conformance-checklist.md)
- UI design conformance review SOP (repeatable audit/change-control procedure): [`docs/sop/ui-design-conformance-review-sop.md`](https://github.com/justinrayshort/os/blob/main/docs/sop/ui-design-conformance-review-sop.md)
- Local machine-checkable UI conformance gate (`cargo xtask docs ui-conformance`) for multi-skin selector scoping, deprecated selector detection (`data-theme`), token/literal hygiene for modern and neumorphic skin overrides, shared primitive token usage, placeholder-copy rejection, and icon-standardization regressions: [`xtask/src/docs.rs`](https://github.com/justinrayshort/os/blob/main/xtask/src/docs.rs)
- Centralized shared icon + primitive abstraction: [`crates/system_ui/src/icon.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/icon.rs), [`crates/system_ui/src/primitives/mod.rs`](https://github.com/justinrayshort/os/blob/main/crates/system_ui/src/primitives/mod.rs)
- Split shell skin/token architecture (shared structure + scoped skin tokens/overrides): [`crates/site/src/theme_shell/`](https://github.com/justinrayshort/os/tree/main/crates/site/src/theme_shell)
- UI evidence automation scripts for screenshot matrix + keyboard smoke traversal: [`scripts/ui/`](https://github.com/justinrayshort/os/tree/main/scripts/ui)
- Theme accessibility preference controls (taskbar tray high-contrast + reduced-motion toggles backed by reducer state/persistence): [`crates/desktop_runtime/src/components.rs`](https://github.com/justinrayshort/os/blob/main/crates/desktop_runtime/src/components.rs), [`crates/desktop_runtime/src/reducer.rs`](https://github.com/justinrayshort/os/blob/main/crates/desktop_runtime/src/reducer.rs)

## Documentation Governance and Contracts (Formal Reference)

- [`docs/reference/documentation-contracts.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/documentation-contracts.md)
- [`docs/reference/owners-and-lifecycle.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/owners-and-lifecycle.md)
- [`docs/reference/documentation-toolchain-and-ci.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/documentation-toolchain-and-ci.md)
- [`docs/reference/documentation-metrics.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/documentation-metrics.md)
- [`docs/reference/rustdoc-and-github-wiki-documentation-strategy.md`](https://github.com/justinrayshort/os/blob/main/docs/reference/rustdoc-and-github-wiki-documentation-strategy.md)

## ADR and SOP Registries

Use the dedicated registry pages for structured access:

- [Reference: Architecture Decision Records](Reference-Architecture-Decision-Records)
- [Reference: Operational Runbooks and SOPs](Reference-Operational-Runbooks-and-SOPs)

## Maintenance Rule

When adding a new design/support artifact:

1. store the canonical file in the appropriate repo directory (`docs/assets`, `docs/reference/openapi`, `docs/adr`, `docs/sop`, etc.)
2. add or update the relevant wiki reference page
3. update [Reference: Documentation Artifact Registry](Reference-Documentation-Artifact-Registry) if the artifact changes the overall inventory
