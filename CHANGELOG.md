# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

What "breaking" means here is exactly what [v1.0 froze](docs/compatibility.md): the named
exports of `@gwinnguyen/qa-skills`, and the documented CLI commands, flags, and exit codes. The
`dist/` layout, internal module boundaries, helper names, and artifact JSON beyond its published
JSON Schema are implementation details and may change in a minor release.

## [Unreleased]

## [1.0.3] — 2026-08-10

This release exists to get a usable README onto the registry. npm renders the README from the
published tarball and offers no way to update it separately, so the 1.0.2 listing kept pointing at a
version of the document that never told a reader how to install the package.

### Fixed

- **`qa-skill draft init --type requirement-analysis` produced a skeleton that could not be
  registered.** Its placeholder `normalizedText` carried no modal verb, so
  `assertRequirementAuthorities` re-derived `ASSUMED` and refused the declared `AUTHORITATIVE` with
  `Requirement authority AUTHORITATIVE disagrees with provenance-derived ASSUMED`, exit `3`. Anyone
  following the documented `draft init` → `workflow bootstrap` path hit it on the first command that
  did real work. The placeholder now reads *"PLACEHOLDER: the system must do one clear, testable
  thing."*, and the four skeletons now bootstrap unedited. No schema, flag, or exit code changed.

### Added

- The authority derivation table in
  [`artifact-authoring.md`](skills/shared/references/artifact-authoring.md#requirement-analysis).
  `authority` was always re-derived from `sourceProvenance.kind` and `normalizedText` rather than
  taken on trust, and the refusal names neither input, so the rule was only discoverable by reading
  `src/planning/authority.ts`.
- [`docs/configuration.md`](docs/configuration.md) — the first documentation of `qa.config.yaml`'s
  `headers` and `hooks` blocks, both of which the schema has always accepted. It states plainly that
  no package-owned code path sends `headers` anywhere, and that hooks declared in config are not
  executable through `workflow run`, which builds its registry with no runners.
- [`docs/README.md`](docs/README.md) — a documentation index over the guides, the shipped references,
  and the ADRs.

### Changed

- **The README is an entry point again.** It gained the install command it never had
  (`npm install --save-dev @gwinnguyen/qa-skills`), a `git clone` for the checkout path it referred to,
  one consistent way to invoke the bin, and a six-step quickstart that was run end to end from a clean
  install — every output in it is the real one. Its three long operational essays moved out intact to
  [`docs/ci-export.md`](docs/ci-export.md), [`docs/execution-lanes.md`](docs/execution-lanes.md), and
  [`docs/compatibility.md`](docs/compatibility.md), each summarized in place with a link.
- The CI recipe calls `./node_modules/.bin/qa-skill` rather than `npx qa-skill`, which contradicted
  the warning three sections above it. A bare `npx` falls back to the registry when the local install
  is missing, which is the one thing a pinned QA gate must not do.
- Source citations of the form `file.ts:39-41` are gone from the README; three of the four had already
  drifted to the wrong lines. The prose names the function or file instead.

## [1.0.2] — 2026-08-07

### Changed

- **The package is now `@gwinnguyen/qa-skills`.** The previous name named a scope that does not
  exist on the registry: `@dangnhit` is the GitHub owner, while the publishing npm account is
  `gwinnguyen`, and npm resolves a scope only to a username or an org. No release was ever
  published under the old name, so nothing can break — but a checkout that ran `npm install` from
  a local path or tarball must update the dependency name.

  Only the npm package name moved. The schema `$id` base stays
  `https://dangnhit.github.io/qa-tester/schemas/` and every repository URL stays
  `github.com/dangnhit/qa-tester`, because those identify the project's source, not its registry
  scope. Published provenance will therefore attest a `@gwinnguyen`-scoped package built from
  `dangnhit/qa-tester`, which is the honest description of both.

## [1.0.1] — 2026-08-05

Everything below came out of a pre-publication audit run over this repository as an open-source
candidate. Nothing here changes the frozen contract: no named export was added or removed, and no
CLI command, flag, or exit code changed. Two entries are worth reading before upgrading — where
the Codex user-scope shim lands, and the `sharp` bump — and both are noted in place.

### Fixed

- `skills install --agent codex --target user` wrote its discovery shim to `~/AGENTS.md`. Codex
  reads global instructions from its Codex home (`~/.codex/AGENTS.md`, or `$CODEX_HOME`), so that
  install was never discovered — the exact failure ADR-0011 exists to close — and it left a stray
  file in the user's home directory. The shim now goes to `~/.codex/AGENTS.md`, and the block says
  which scope it was installed for instead of always claiming "this project".
- `skills verify` exited `5` (`ABORTED_OR_INTERNAL`) with a raw `ENOTDIR` when the skill bundle
  held any file at its root, because the drift walk assumed every managed top-level entry was a
  directory. It now reports such a file like any other managed file.
- Two high-severity advisories in the production dependency tree: `fast-uri`
  (GHSA-7p8r-x3mc-p8w7, reached through `ajv`) and `sharp` (GHSA-f88m-g3jw-g9cj, inherited libvips
  CVE-2026-33327/33328/35590/35591). `sharp` moves from `^0.34.3` to `^0.35.3`.

### Added

- `skills/NOTICE.md` ships inside the canonical bundle, so a copy installed into another
  repository does not arrive stripped of the license it is under.
- `fixtures/sarif/NOTICE.md` records the provenance and OASIS terms of the vendored SARIF 2.1.0
  schema, the one piece of third-party content in this repository. It is a test fixture and is
  absent from every published tarball.
- A Claude Code marketplace entry and a `qa-skills-bootstrap` plugin. The plugin carries one skill
  whose only job is to resolve the runtime and run `skills install`; it deliberately carries no
  copy of the eight canonical `SKILL.md` files, which would put a second definition outside the
  installer's checksum and Runtime Binding manifest.
- A tag-triggered release workflow that re-runs the full gate on the tagged commit, refuses when
  the tag and `package.json` disagree, and publishes with provenance behind a reviewed
  environment.
- `CODE_OF_CONDUCT.md`, and this changelog.

### Changed

- Published under a personal namespace: the package was renamed to `@dangnhit/qa-skills` and the
  schema `$id` base to `https://dangnhit.github.io/qa-tester/schemas/`. (The package name moved
  again in 1.0.2, to `@gwinnguyen/qa-skills`; this entry records what 1.0.1 itself carried.)
- `NOTICE` now travels in the npm tarball (npm force-includes `LICENSE` but not `NOTICE`), no
  longer claims the package bundles its dependencies, and no longer cites a file absent from the
  tarball.
- `LICENSE` restores the `APPENDIX` heading and instruction paragraph, so the file is once again
  an unmodified copy of the Apache-2.0 text for automated license detection.
- README documents every path an install writes — including that `--agent codex` edits a
  marker-bounded block inside the user's own `AGENTS.md` — and that the `sharp` dependency runs an
  install hook which can compile libvips from source.
- `package.json` declares `publishConfig` (public access, provenance), a `prepack` build guard so
  a manual publish cannot ship a stale or unbuilt `dist/`, and a `./package.json` export subpath.

## [1.0.0] — 2026-08-05

First stable release; the public contract described above is frozen for the whole `1.x` range.

[Unreleased]: https://github.com/dangnhit/qa-tester/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/dangnhit/qa-tester/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/dangnhit/qa-tester/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/dangnhit/qa-tester/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/dangnhit/qa-tester/releases/tag/v1.0.0
