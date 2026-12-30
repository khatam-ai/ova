# Proposal

## Why

The Blood image exists on this machine and the verify script only prints a plan. A first feature would stop on an empty pin, and CI cannot see a local image tag. The compiler in that image has `check`, `lint`, `test`, and `build`. It has no line-coverage flag, so the 80 percent gate cannot run yet.

## What Changes

- Point the toolchain pin at `localhost/ova-blood:0.0.28` and the verbs that image actually has. Do not invent a formatter or a coverage flag.
- Make verify run that image through Podman, or through Docker when Podman is absent. Mount the repo and the cache. Do not delete the cache.
- Make CI build the image from `build/images/blood/` before verify. Do not pull a local-only tag.
- Add a smoke package outside `ova-core` so the toolchain can be proven without writing the first feature.
- Keep the 80 percent gate for a real report. A missing report SHALL NOT fail the build.

## Capabilities

### New Capabilities

- `toolchain-verify`: Run the pinned Blood image for check, lint, test, and build, locally and in CI, including a smoke package that is not a library module.

### Modified Capabilities

- `module-build`: A missing coverage report does not fail the build. The 80 percent minimum still applies when a report is present.

## Impact

- `agent/build/toolchain.yaml`, `agent/build/verify`, and `.github/workflows/verify.yml`.
- New smoke package under `build/smoke/`.
- The image files already written under `build/images/blood/`, plus the `./setup` and `README.md` edits, are part of this change. They are not committed yet.
- No edit to `ova-core/` or to `implementation-order`.

## Out of scope

- Implementing a library capability, including a hello world inside `ova-core`.
- Choosing a package registry, publishing packages, or publishing the docs site.
- Inventing a coverage report so the 80 percent gate can pass.
- Promoting `nightly` to `main`, or filling the queue predicate.
- Inventing Blood package names or a directory layout beyond what `blood new --lib` writes for the smoke package.
