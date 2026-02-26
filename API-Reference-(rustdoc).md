# API Reference (rustdoc)

The authoritative API reference is generated from Rust source using `rustdoc`.

## Local Generation

Run the following from the repository root:

```bash
cargo doc --workspace --no-deps
```

Open `target/doc/index.html` in a browser.

## CI Validation

- Documentation CI builds rustdoc for the workspace
- Documentation CI runs `cargo test --workspace --doc` so documented examples stay valid

## Usage in Wiki Pages

- Link to rustdoc items instead of copying signatures into wiki pages.
- Prefer fully qualified paths in prose (for example, `desktop_runtime::reduce_desktop`).
- If a wiki page explains a workflow that depends on API behavior, include a rustdoc link and note the relevant crate/module.
