# Tasks

## 1. Pin and run

- [x] 1.1 Fill `agent/build/toolchain.yaml` with `image: localhost/ova-blood:0.0.28`, `cache: .blood-cache`, `command: blood check`, `format: blood lint --fix --dry-run`, and `analyze: blood lint`, in that order. Check: `python3 -c "import pathlib; t=pathlib.Path('agent/build/toolchain.yaml').read_text().splitlines(); assert t[0]=='image: localhost/ova-blood:0.0.28' and 'blood lint --fix --dry-run' in t[3]"`
- [x] 1.2 Teach `agent/build/verify` to run the pin image when `--print-plan` is absent. Use `podman` if it is on PATH, otherwise `docker`. Mount the repo at `/src` and the cache directory at `/src/.blood-cache`. Do not delete the cache. Run `blood --version` first. Check: `agent/build/verify | grep -q 'blood 0.0.28'`

## 2. Smoke package

- [x] 2.1 Create `build/smoke/` with `blood new --lib` inside `localhost/ova-blood:0.0.28`. Do not write under `ova-core/`. Check: `test -f build/smoke/package.blood && test -z "$(git status --short -- ova-core)"`
- [x] 2.2 Run `blood test` for `build/smoke` inside the image and fail verify when that test exits non-zero. Check: `podman run --rm --network=none -v "$PWD:/src" -w /src localhost/ova-blood:0.0.28 blood test build/smoke`

## 3. Full verify and CI

- [x] 3.1 Make `agent/build/verify` run `blood check`, `blood lint --fix --dry-run`, `blood lint`, `blood test`, and `blood build` against `build/smoke`, stopping on the first failure. Check: `agent/build/verify`
- [x] 3.2 Confirm empty coverage input still exits zero, and `ova-core 79` still fails. Check: `printf '' | agent/build/coverage-gate && ( printf '%s\n' 'ova-core 79' | agent/build/coverage-gate >/tmp/ova-cov.out; test $? -ne 0 ) && grep -q ova-core /tmp/ova-cov.out`
- [x] 3.3 Point `.github/workflows/verify.yml` at `build/images/blood/build` and then `agent/build/verify`. It must not pull `localhost/ova-blood`. Check: `grep -q 'build/images/blood' .github/workflows/verify.yml && ! grep -q 'docker pull localhost/ova-blood' .github/workflows/verify.yml`

## 4. Keep the image files

- [x] 4.1 Leave `build/images/blood/`, the `./setup` image check, and the README setup sentence in the tree. Do not revert them. Check: `test -f build/images/blood/Dockerfile && grep -q 'ova-blood' setup && grep -q 'Blood image' README.md`

## Workflow follow-up

- Archive this change only after Review passes.
- Do not start a library capability as part of that archive.
