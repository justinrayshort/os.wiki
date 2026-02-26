# Explanations

Explanations provide the conceptual narrative of the project. This category is where contributors learn why the system is shaped the way it is, which tradeoffs matter, and how the major abstractions fit together.

Read these pages in order to build a coherent mental model before relying on task guides or implementation details.

## Narrative Sequence (Read in Order)

1. [Explanation: System Architecture Overview](Explanation-System-Architecture-Overview)
   - Establishes the system shape, major crates, and high-level control flow.
2. [Explanation: Browser Host Boundary and Storage Model](Explanation-Browser-Host-Boundary-and-Storage-Model)
   - Explains the runtime/effect boundary, typed host contracts, persistence model, and migration constraints.
3. [Explanation: Technology Choices and Tooling Ecosystem](Explanation-Technology-Choices-and-Tooling-Ecosystem)
   - Explains why the project uses Rust + WASM + Leptos, a multi-crate workspace, `xtask`, and local validation workflows.
4. [Explanation: Performance Engineering Strategy](Explanation-Performance-Engineering-Strategy)
   - Explains the measurement-first optimization process and the tooling model used for repeatable performance work.
5. [Explanation: Documentation Architecture and Governance](Explanation-Documentation-Architecture-and-Governance)
   - Explains the wiki/`rustdoc`/`docs/` split, Diataxis enforcement, and documentation maintenance rules.

## What Explanations Cover

Explanations answer questions such as:

- Why is the desktop runtime implemented around reducer state transitions and effect intents?
- Why is there a typed host boundary and a storage migration path?
- Why this technology stack and tooling approach instead of simpler ad hoc scripts?
- Why are performance and documentation workflows treated as first-class engineering systems?

## Category Boundary

An explanation page should:

- clarify architecture, constraints, and rationale
- name important abstractions and their responsibilities
- describe tradeoffs and intended evolution
- point to [Reference](API-Reference-(rustdoc)) for exact facts and [How-To Guides](How-To-Guides) for procedures

An explanation page should not provide a step-by-step operational checklist.

## Related Categories

- [Tutorials](Tutorials) for hands-on onboarding
- [How-To Guides](How-To-Guides) for task completion
- [Reference](API-Reference-(rustdoc)) for exact APIs, commands, diagrams, and registries
