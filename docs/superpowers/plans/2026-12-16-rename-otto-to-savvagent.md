# rename-otto-to-savvagent Implementation Plan

**Goal:** Rename every `otto`-derived crate, binary, path, env var, keyring service, WIT package and
identifier to `savvagent`, with no compatibility shim, in one PR that keeps every gate green.

**Architecture:** Naming only. No turn-loop, host-swap, provider-transport or tool-dispatch change.

**Tech Stack:** Rust 2024 Cargo workspace, `git mv`, scripted `perl` substitution, `cargo`,
`cargo-component` + `just build-fixtures` for the WASM fixtures.

**Spec:** `docs/superpowers/specs/2026-12-16-rename-otto-to-savvagent-design.md`

## File Map

- Moved: `crates/otto` → `crates/savvagent`; `crates/otto-{protocol,mcp,host,plugin,plugin-wit,plugin-wasm,fence,canvas}` → `crates/savvagent-*`; `crates/savvagent/src/bin/otto-*.rs` → `savvagent-*.rs`.
- Modified: every tracked text file mentioning `otto` except dated `CHANGELOG.md` sections and existing `docs/superpowers/{specs,plans}` files.
- Rebuilt: `crates/savvagent-plugin-wasm/tests/fixtures/*.wasm`.
- Regenerated: `Cargo.lock`.

## Task 1: Move crates and binaries

- [ ] `git mv` each `crates/otto*` directory and each `src/bin/otto-*.rs` file.

## Task 2: Substitute names

- [ ] Rewrite GitHub URLs to `savvagent/savvy-cli`, then `otto`/`Otto`/`OTTO` → `savvagent`/`Savvagent`/`SAVVAGENT`, skipping `bottom`/`Bottom` and the historical records.
- [ ] Fix CLAUDE.md's repo section by hand; add the `[Unreleased]` CHANGELOG entry.

## Task 3: Splash logo

- [ ] Restore the `SAVVAGENT` logo rows from before #69 and set `LOGO_WIDTH` to 78; `logo_rows_match_logo_width` passes.

## Task 4: Lockfile and fixtures

- [ ] `cargo check --workspace` to regenerate `Cargo.lock`.
- [ ] `just build-fixtures` and commit the rebuilt `.wasm` files.

## Task 5: Verify

- [ ] AC-1 grep is empty.
- [ ] Gates: fmt, clippy, build, test (with `RUSTFLAGS="-D warnings"`), `dist plan`, the two `awk` guards, example plugins build.
- [ ] `cargo build` produces `target/debug/savvagent` and `target/debug/savvagent-tool-fs`; the TUI starts.
