# Design

## Context

See proposal.md for why. `localhost/ova-blood:0.0.28` already builds from `build/images/blood/` and prints `blood 0.0.28`. Those files are uncommitted. `agent/build/verify` only prints a plan and fails when the pin is empty. `blood --help` in that image lists `check`, `lint`, `test`, and `build`. It does not list a format verb or a coverage flag. `lint --fix` is the formatter.

## Goals / Non-Goals

**Goals:**

- Name the pin fields and the smoke package before verify calls them.
- Make one script the local and CI entry. CI builds the image first.

**Non-Goals:**

- A coverage number the compiler cannot emit.
- A registry upload.

## Decisions

### Pin

Path: `agent/build/toolchain.yaml`. Same fields, now filled:

- `image`: `localhost/ova-blood:0.0.28`
- `cache`: `.blood-cache`
- `command`: `blood check`
- `format`: `blood lint --fix --dry-run`
- `analyze`: `blood lint`

`blood test` and `blood build` are extra steps in verify, not extra pin fields. Empty `image` or empty `command` still fails, as the current spec requires.

Alternative: leave the pin empty and pass flags only in CI. Rejected. Local and CI would drift.

### Run record

`agent/build/verify` without `--print-plan` runs the image. The plan mode stays for fixtures.

The run mounts the repo at `/src` and the cache directory at `/src/.blood-cache`. It sets the container working directory to `/src`. It does not pass a delete of that directory. Engine is `podman` when it is on PATH, otherwise `docker`.

Commands, in order, each in the image: `blood check`, `blood lint --fix --dry-run`, `blood lint`, `blood test`, `blood build`. The first failure stops the run. `--print-plan` does not run them.

### Smoke package

Path: `build/smoke/`. Created with `blood new --lib` inside the image, then one test the generator does not already provide only if `blood test` would otherwise have nothing to run. No file under `ova-core/`.

### CI

`.github/workflows/verify.yml` checks out the repo, runs `build/images/blood/build`, then `agent/build/verify`. It does not pull `localhost/ova-blood`. GitHub's runner has Docker. The build script already accepts Docker when Podman is absent.

## Risks / Trade-offs

- [The local tag is not a digest] → The Dockerfile pins the Ubuntu digest and the tarball checksum. The tag is the name verify runs. A digest pin of our own image waits until a registry exists.
- [CI build is slow] → Accepted. Pulling a local tag is impossible on a fresh runner.
- [80 percent stays unused] → The gate still rejects a bad report. It does not invent one.

## Migration Plan

Fill the pin, teach verify to run, add the smoke package, and point the workflow at the image build. Rollback is restoring the empty pin and the plan-only verify. Leave the image files. They are the toolchain.

## Open Questions

None that change the specs. The queue predicate and the registry stay unset.
