# OS Wiki

This GitHub Wiki is the high-level documentation surface for the `os` project.

## Diataxis Layout

- Tutorials: learning-oriented walkthroughs for end-to-end outcomes
- How-To Guides: task-focused procedures for specific goals
- Explanations: rationale, tradeoffs, and architecture context
- API Reference: generated from `rustdoc` in the main repository (not hand-written here)

## Start Here

- [Tutorials](Tutorials)
- [How-To Guides](How-To-Guides)
- [Explanations](Explanations)
- [API Reference (rustdoc)](API-Reference-(rustdoc))
- [Contributing to Docs](Contributing-to-Docs)
- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

## Source of Truth Split

- Code-level API behavior and signatures: `rustdoc` generated from the Rust workspace
- High-level usage guidance and rationale: this GitHub Wiki

When public APIs change, update rustdoc first, then update impacted wiki pages in the same review cycle.

## Migrated Maintainer Docs

The project’s maintainer-facing tutorial/how-to/explanation content for documentation operations has been migrated into this wiki and linked from the category indexes above. The repo-native `docs/tutorials`, `docs/how-to`, and `docs/explanation` pages now act as validated pointers to the canonical wiki pages to avoid duplicate maintenance surfaces.
