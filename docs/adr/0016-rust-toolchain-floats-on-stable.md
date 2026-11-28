# 0016: The Rust toolchain floats on the latest stable release

- status: accepted
- date: 2026-11-28
- requirements: REQ-REPO-005, REQ-REPO-011

## Context

REQ-REPO-005 pins every development tool in `mise.toml`, the Rust toolchain included: `rust-toolchain.toml`, `mise.toml` and `mise.lock` each named `1.99.0`, and `rust-toolchain.toml` called that pin the MSRV. Every Rust release (every six weeks) then needed a three-file bump. Until someone made it, the workspace could not use new syntax, new lints or compiler improvements. Rust 1.x promises that code which compiles on one stable release compiles on the next, so the risk the pin guards against is small: an occasional new lint, or a changed diagnostic. `Cargo.toml` already declares the floor separately as `rust-version = "1.99"`.

## Options considered

1. **Keep the exact pin** in all three files. Builds are reproducible to the compiler patch release. But every release needs a manual bump, and the code stays behind until that bump lands.
2. **Float on `stable`**: `rust-toolchain.toml` names `channel = "stable"`, rustup installs the latest release locally and in CI, and mise no longer manages Rust. A new release is picked up with no change to the repository. Anything it breaks is fixed in-repo when it lands. A run's compiler version is still recorded (evidence manifests store `rustc -V`; the CI cache keys on it).
3. **Float in `mise.toml`** (`rust = "stable"`). mise.lock resolves that to an exact version under `MISE_LOCKED=1`, so this is option 1 with a different file.

## Decision

Option 2. Other development tools stay pinned in `mise.toml` and locked in `mise.lock`, since their output formats and rule sets change in ways that are not compatible. The Rust toolchain comes from `rust-toolchain.toml` through rustup. `rust-version` in `Cargo.toml` is the declared floor and is not tested in CI, because PathTrace ships binaries, not a library. Nightly remains in use only for cargo-fuzz (`mise run fuzz`, `cargo +nightly`). REQ-REPO-005 is dropped and replaced by REQ-REPO-011.

## Consequences

No toolchain bumps. A new stable release can turn CI red, usually through a new clippy lint under `-D warnings`. The fix is a normal commit. Two runs on different days may use different compilers; the manifest's `rustc` field says which. To reverse this, set an exact `channel` again and restore the `rust` entry in `mise.toml` and `mise.lock`.
