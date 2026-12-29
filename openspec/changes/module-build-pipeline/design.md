# Design

## Context

See proposal.md for why. Library directories already exist. `ova-docs/` is not a library package. The agent host has no Docker daemon and no Blood compiler. The image digest is not known. This change adds the gates and the workflows. It does not invent a compiler command.

## Goals / Non-Goals

**Goals:**

- Name the pin file, the plan, the coverage report, and the publish decision before any workflow calls them.
- Make every gate a command with a fixture, so apply can run without Docker and without Blood.

**Non-Goals:**

- A compiler flag, a formatter name, or a package layout.
- Installing Docker.

## Decisions

### Pin file

Path: `agent/build/toolchain.yaml`.

Fields, in this order:

- `image`: string, a digest, empty until the human sets it
- `cache`: string, default `.blood-cache`
- `command`: string, empty until the human sets it
- `format`: string, empty until the human sets it
- `analyze`: string, empty until the human sets it

Empty `image` or empty `command` makes verify exit non-zero. Empty `format` or empty `analyze` does the same. The file does not gain a guessed command.

Alternative: hard-code a Docker Hub name. Rejected. No public Blood image is known.

### Plan

`agent/build/verify --print-plan` writes this shape to stdout. It does not run the image.

```text
image: <digest or empty>
cache: .blood-cache
delete-cache: no
package: ova-core
package: ova-clustering
program: <example-dir>
depends: none
```

Packages come from `deliberations/libraries.md` directories that exist in the tree, minus `ova-docs/`. Programs come from immediate child directories of each `<library>-examples/` directory. A `--root` flag points the command at a fixture tree so the example scenario does not depend on the real tree having two examples.

The plan never lists a package whose dependency list is every module. `depends: none` is the BOM line.

### Coverage report

Path given to `agent/build/coverage-gate`. One module per line: `name percent`. Lines for paths containing `examples` or `generated` are ignored. Exit non-zero when the minimum of the remaining percents is under 80. Print the module that set the minimum.

### Publish guard

`agent/build/publish-guard` reads `--ref`, `--sha`, and `--published` (a file of tags already published, one per line).

Stdout is two lines:

```text
publish: yes|no
version: <version or none>
```

Rules: pull request and any branch other than `nightly` print `publish: no`. Tag `vX.Y.Z` not in the published file prints `publish: yes` and `version: vX.Y.Z`. The same tag in the file exits non-zero and does not print `publish: yes`. Branch `nightly` prints `publish: yes` and `version: 0.0.0-nightly.<sha>` on every call.

`agent/build/docs-guard` uses the same ref rules and prints `docs-publish: yes|no` and `packages: no`.

### Workflows

Four files, each calling the commands above. None of them names a Blood binary.

- `.github/workflows/verify.yml` runs verify and the coverage gate.
- `.github/workflows/build.yml` runs the plan and uploads CI artifacts. It does not call the publish guard's yes path.
- `.github/workflows/docs.yml` runs the docs guard.
- `.github/workflows/publish.yml` runs only when the publish guard prints `publish: yes`.

The container invocation, when the pin is filled, mounts `cache` and runs as the host uid. That invocation stays behind the empty-command failure until the human sets the pin. The workflow YAML may contain the `docker run` line only as a call to `agent/build/verify`, not as an inlined compiler command.

## Risks / Trade-offs

- [Local verify fails until Docker and the pin exist] → Fail closed. A green local build without the image would be a lie.
- [80 percent blocks the first real module] → The gate is in the command. Lowering it is a one-line change to the gate and the spec, not a workflow rewrite.
- [Registry vendor is unnamed] → The guard decides whether to publish. The upload command stays a slot in `publish.yml`, called only after `publish: yes`. This change does not pick a registry.

## Migration Plan

Add the files. No library source moves. Rollback is deleting `agent/build/` and `.github/workflows/` added here, and this change. Leave `nightly` in place.

## Open Questions

None that change the specs. The image digest and the toolchain commands are deliberately empty.
