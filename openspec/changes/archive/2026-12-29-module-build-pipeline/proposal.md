# Proposal

## Why

Ova has library directories and no way to compile them. The Blood compiler is not on the agent machine, and no public Blood specification names its tools. A build that is not pinned will drift between an agent, a pull request, and `nightly`. Users need to depend on one module without taking the rest.

## What Changes

- Build and verify through one pinned container image that holds the Blood compiler and the formatter and analyzer that ship with it. Do not add a second linter beside that toolchain.
- Compile incrementally. The compiler's own cache directory survives the container. A run that discards it is not incremental.
- Emit one package per library module and one program per example. Examples build alone. No package depends on every module.
- Ship a BOM that pins one version for the set and depends on nothing. A tag `vX.Y.Z` is immutable. `nightly` publishes `0.0.0-nightly.<sha>` on every push to that branch.
- Fail the build when any library module is under 80% line coverage. The gate is the minimum across modules, not the average. Count library sources only. Do not count examples or generated code.
- Add four GitHub Actions workflows: verify, build, docs, publish. A pull request uploads CI artifacts and does not publish to the registry.

## Capabilities

### New Capabilities

- `module-build`: Incremental per-module packages, separate example programs, and the format, analysis, test, and coverage gates.
- `artifact-publish`: Registry publication on a version tag, and on `nightly` only otherwise.
- `docs-check`: A docs workflow separate from the library build. It checks on pull requests and publishes only from a tag or `nightly`.

### Modified Capabilities

None. `capability-pipeline` and `module-allowlist` stay as they are.

## Impact

- New workflows under `.github/workflows/`.
- `agent/standards/code.md` gains the format and analysis commands after the image is known. It does not gain an invented style guide.
- No library module source. No edit to `implementation-order`.
- The agent host has no Docker daemon today. Until that daemon exists, local verify cannot match CI.

## Out of scope

- Installing Docker on the agent machine, and choosing the image name or digest. The human supplies those. This change does not invent them.
- Blood compiler flags, package names, and directory layout. Those stay in the image and in `agent/standards/`. This change does not invent Blood's runtime.
- A meta-package that depends on every module.
- An API-compatibility gate before the first `v1` tag.
- Publishing to the registry from any branch other than `nightly`, or from an existing tag a second time.
- Promoting `nightly` to `main`.
- Implementing a library capability.
