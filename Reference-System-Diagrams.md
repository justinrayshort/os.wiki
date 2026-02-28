# Reference: System Diagrams

This page contains source-controlled Mermaid diagrams for the current system and documentation architecture. Diagrams are reference material: they describe structure and flow without prescribing implementation changes.

## 1. Runtime Architecture (Current)

```mermaid
flowchart LR
  U["Browser User"] --> SITE["crates/site\n(routes + deep-link parsing)"]
  SITE --> RT["crates/desktop_runtime\nstate + reducer + shell UI"]
  RT --> APPS["crates/apps/*\nwindow content UIs"]
  RT --> EFX["RuntimeEffect execution\n(persistence/focus/url/sound)"]
  EFX --> PH["crates/platform_host\nshared contracts + models"]
  EFX --> PHW["crates/platform_host_web\nbrowser adapter wiring"]
  EFX --> TAU["crates/desktop_tauri\nnative transport/bootstrap"]
  PHW --> WEB["Browser APIs\nIndexedDB / Cache API / localStorage / File System Access"]
  TAU --> NATIVE["Tauri commands\nnative storage / fs / notifications"]
```

## 2. Deep-Link to Window Open Flow

```mermaid
sequenceDiagram
  participant User
  participant Site as site::web_app
  participant Runtime as desktop_runtime::reduce_desktop
  participant Shell as desktop_runtime components
  participant Host as platform_host services

  User->>Site: Visit /?open=notes:hello-world&open=terminal
  Site->>Site: parse_deep_link_from_parts(...)
  Site->>Shell: dispatch DesktopAction::ApplyDeepLink
  Shell->>Runtime: reduce_desktop(...)
  Runtime-->>Shell: RuntimeEffect::ParseAndOpenDeepLink + state/effects
  Shell->>Runtime: build_open_request_from_deeplink(...) and open windows
  Runtime-->>Shell: RuntimeEffect::PersistLayout / FocusWindowInput / ...
  Shell->>Host: persist durable layout / theme / terminal history
```

## 3. Persistence Model (Current Compatibility State)

```mermaid
flowchart TD
  DS["DesktopState snapshot"] --> ENV["AppStateEnvelope\n(system.desktop)"]
  ENV --> IDB["IndexedDB\nretrodesk_os.app_state"]

  THEME["Desktop theme"] --> LS1["localStorage\nretrodesk.theme.v1"]
  HIST["Terminal history"] --> LS2["localStorage\nretrodesk.terminal_history.v1"]
  LEGACY["Legacy boot snapshot compat"] --> LS3["localStorage\nretrodesk.layout.v1"]

  EXPLORER["Explorer previews"] --> CACHE["Cache API\nretrodesk-explorer-cache-v1"]
  EXPLORER --> FS["IndexedDB VFS or File System Access API"]
```

## 4. Documentation System Artifact Access Model

```mermaid
flowchart LR
  CODE["Rust code + comments"] --> RD["rustdoc (API reference)"]
  REPO["docs/ (ADR/SOP/reference/assets)"] --> XT["cargo xtask docs validators"]
  WIKI["GitHub Wiki (Diataxis + reference indexes)"] --> USERS["Readers / Contributors"]
  RD --> WIKI
  REPO --> WIKI
  XT --> REPO
```

## Related Pages

- [Reference: System Architecture Map](Reference-System-Architecture-Map)
- [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
- [Reference: Design Materials and Artifacts](Reference-Design-Materials-and-Artifacts)
