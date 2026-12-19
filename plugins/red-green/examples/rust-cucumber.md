# red-green

How this project runs the `red-green` workflow. Copy to
`.claude/red-green.md` and adjust.

- **Features:** `crates/engine/tests/*.feature`
- **Tests:** `crates/engine/tests/**/*.rs`
- **Source:** `crates/engine/src/`
- **Public API:** everything `crates/engine/src/lib.rs` re-exports.
  Read its `pub` signatures and doc comments, never function bodies.
- **Stub:** `todo!()`
- **Test:** `cargo test -p engine`
- **Format:** `cargo fmt -p engine`
- **Notes:**
  - Each feature has its own [cucumber](https://crates.io/crates/cucumber)
    runner beside it, sharing its name: `tests/browsing.rs` runs
    `tests/browsing.feature`. A new feature needs a new runner and a
    `[[test]]` entry with `harness = false` in `Cargo.toml`.
  - A file of stubs carries `#![allow(unused_variables)]`. Delete it once
    the bodies it covers exist.
