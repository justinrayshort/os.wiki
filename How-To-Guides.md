# How-To Guides

How-to guides are task-focused procedures for contributors who already understand the project's basics and need to accomplish a specific development, debugging, verification, or documentation job.

## When to Use This Category

Use a how-to guide when you are asking:

- "How do I run the right verification workflow for this change?"
- "How do I add a new desktop app or wire it into the runtime?"
- "How do I investigate persistence behavior and explorer state?"
- "How do I update docs in the same PR without missing required artifacts?"

If you are still building your mental model, complete the [Tutorials](Tutorials) and read the [Explanations](Explanations) first.

## Guide Index by Job

### Verification and release-readiness

- [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- [How to Run Performance Benchmarks and Profiles](How-to-Run-Performance-Benchmarks-and-Profiles)

### Feature integration and implementation work

- [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App)

### Debugging and investigation

- [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State)

### Documentation and governance workflow

- [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)

## Category Boundary (Strict)

A how-to guide should:

- target one concrete outcome
- provide explicit steps and validation checks
- include failure handling or recovery guidance when relevant
- link to [Reference](API-Reference-(rustdoc)) for exact facts and [Explanations](Explanations) for rationale
- use the shared instructional template (`Outcome`, `Entry Criteria`, `Procedure`, `Validation`, `Next Steps`)

A how-to guide should not:

- become a beginner tutorial
- carry broad architectural history
- duplicate API or registry data maintained in reference pages

## Common Starting Points

- Preparing a PR -> [How to Run Local Verification and Docs Checks](How-to-Run-Local-Verification-and-Docs-Checks)
- Adding runtime functionality -> [How to Add or Integrate a Desktop App](How-to-Add-or-Integrate-a-Desktop-App)
- Investigating storage behavior -> [How to Investigate Persistence and Explorer State](How-to-Investigate-Persistence-and-Explorer-State)
- Updating docs with code changes -> [How to Update Documentation in a Pull Request](How-to-Update-Documentation-in-a-Pull-Request)
