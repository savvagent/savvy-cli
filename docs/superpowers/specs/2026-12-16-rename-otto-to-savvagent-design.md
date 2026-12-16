# Rename project from otto to savvagent — design

Date: 2026-12-16
Status: IMPLEMENTED (#194)
Source: savvagent/savvy-cli#192

## Problem

The project was renamed from `savvagent` to `otto` in #52 and is now being renamed back. `otto` is the
crate-name prefix, the binary name, the config directory (`~/.otto/`), the project-context file
(`OTTO.md`), the keyring service, every `OTTO_*` environment variable, the WIT package
(`otto:plugin`), the plugin manifest key (`[plugin].otto`), the splash logo, the release asset names,
and the hardcoded GitHub repository in self-update and the changelog viewer.

## Goal & Success Criteria

Every `otto`-derived name becomes its `savvagent` equivalent, and the workspace stays green.

- AC-1: No tracked file outside the historical records (see Assumptions) contains `otto`
  case-insensitively, apart from unrelated words such as `bottom`.
- AC-2: Every gate in CLAUDE.md passes, and the example plugins build against `savvagent:plugin`.
- AC-3: `cargo build` produces `savvagent` and `savvagent-tool-fs`, and the TUI starts.
- AC-4: `CHANGELOG.md` `[Unreleased]` names the breaking rename.

## Approach

A mechanical sweep in one PR, the reverse of #52:

1. `git mv crates/otto{,-*} crates/savvagent{,-*}` and `crates/savvagent/src/bin/otto-*.rs` →
   `savvagent-*.rs`.
2. Scripted, case-preserving substitution across tracked text files: `otto` → `savvagent`, `Otto` →
   `Savvagent`, `OTTO` → `SAVVAGENT`, skipping `bottom`/`Bottom`. GitHub URLs
   `savvagent/otto` and `savvagent/otto-cli` become `savvagent/savvy-cli`, the repo's current name.
3. Restore the `SAVVAGENT` splash logo that #69 replaced (`LOGO_WIDTH` 78).
4. Rebuild the committed `.wasm` fixtures with `just build-fixtures`, since they embed the WIT package
   name.
5. Regenerate `Cargo.lock`, fix up CLAUDE.md's repo section by hand, and add the `[Unreleased]`
   CHANGELOG entry.

## Public-interface changes

**Breaking, comprehensively:** binaries, crate names, `~/.otto/`, `OTTO.md`, project `.otto/` directories, keyring service,
every env var (including `OTTO_PROJECT_DIR`, which hooks receive), WIT package, plugin manifest key, `SourceScope` variants, release asset names
(`otto-installer.sh` → `savvagent-installer.sh`, `otto-<target>.tar.gz` → `savvagent-<target>.tar.gz`).
No compatibility shim or migration. Takes a MINOR bump at release.

## Assumptions

- "Consider only this repo, nothing else" means no migration for existing installs, no GitHub
  repository rename, and no changes to other repos. Existing installs move `~/.otto` by hand and
  re-run `/connect`. Settings left under the old names stop applying silently, including deny rules
  in `~/.otto/permissions.toml` and `OTTO.md` front-matter, project `.otto/` hooks, and
  `OTTO_TOOL_*_ROOT` confinement, so the CHANGELOG gives exact steps to run before the first
  launch. A version from before 0.24.0 may have left `~/.savvagent/` and `savvagent` keyring entries,
  which the new binary picks up again; the steps cover both. A startup warning for leftover `otto`
  state is a follow-up, not part of this change. An old binary's `/update` looks for `otto-*` assets and will not find them in
  the next release, so those installs reinstall with the new installer.
- Historical records keep the old name: dated `CHANGELOG.md` sections and the existing files under
  `docs/superpowers/{specs,plans}`. They describe what shipped, under the name it shipped as.
- GitHub URLs point at `savvagent/savvy-cli` (what `origin` resolves to today) rather than a
  name the repo does not have.
- `provider-*` and `tool-*` crate directories keep their names, as in #52.

## Risks

- A missed reference in ~460 files. Mitigation: the AC-1 grep runs as its own task.
- Committed `.wasm` fixtures silently testing the old ABI. Mitigation: rebuilt and committed.
