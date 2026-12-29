# Tasks

## 1. Toolchain pin and plan

- [x] 1.1 Create `agent/build/toolchain.yaml` with `image`, `cache`, `command`, `format`, and `analyze`, in that order. `image`, `command`, `format`, and `analyze` are empty. `cache` is `.blood-cache`. Check: `python3 -c "import pathlib; t=[l.split(':')[0] for l in pathlib.Path('agent/build/toolchain.yaml').read_text().splitlines() if l.strip()]; assert t==['image','cache','command','format','analyze']"`
- [x] 1.2 Add `agent/build/verify`. With the empty pin, `--print-plan` exits non-zero and names `image`. It does not run a container. Check: `( agent/build/verify --print-plan > /tmp/ova-verify.out; test $? -ne 0 ) && grep -q image /tmp/ova-verify.out`
- [x] 1.3 Teach `--print-plan` to accept `--root` and `--pin`. A fixture root with `ova-core/` and `ova-core-examples/one` plus `ova-core-examples/two`, and a pin whose fields are non-empty, prints `package: ova-core`, two `program:` lines, `delete-cache: no`, the same cache path on a second run, and `depends: none`. It does not print a package that lists every library. Check: `agent/build/verify --print-plan --root agent/build/fixtures/tree --pin agent/build/fixtures/pin.yaml > /tmp/ova-plan.txt && agent/build/verify --print-plan --root agent/build/fixtures/tree --pin agent/build/fixtures/pin.yaml > /tmp/ova-plan-2.txt && cmp /tmp/ova-plan.txt /tmp/ova-plan-2.txt && grep -q 'package: ova-core' /tmp/ova-plan.txt && test "$(grep -c '^program:' /tmp/ova-plan.txt)" = 2 && grep -q 'delete-cache: no' /tmp/ova-plan.txt && grep -q 'depends: none' /tmp/ova-plan.txt`

## 2. Coverage gate

- [x] 2.1 Add `agent/build/coverage-gate`. Ignore lines whose module name contains `examples` or `generated`. Exit non-zero under 80, naming the module that set the minimum. Exit zero when every counted module is at 80 or higher. Check: `( printf '%s\n' 'ova-core 90' 'ova-clustering 79' | agent/build/coverage-gate > /tmp/ova-cov.out; test $? -ne 0 ) && grep -q ova-clustering /tmp/ova-cov.out && printf '%s\n' 'ova-core 80' 'ova-clustering 80' | agent/build/coverage-gate`

## 3. Publish and docs guards

- [x] 3.1 Add `agent/build/publish-guard` with `--ref`, `--sha`, and `--published`. A pull request and branch `main` print `publish: no`. Tag `v1.2.3` absent from the published file prints `publish: yes` and `version: v1.2.3`. The same tag present in the file exits non-zero and does not print `publish: yes`. Branch `nightly` with sha `abc123` prints `publish: yes` and `version: 0.0.0-nightly.abc123` on two calls. Check: `agent/build/publish-guard --ref refs/pull/1/merge --sha abc123 --published agent/build/fixtures/empty.txt | grep -q 'publish: no' && agent/build/publish-guard --ref refs/heads/main --sha abc123 --published agent/build/fixtures/empty.txt | grep -q 'publish: no' && agent/build/publish-guard --ref refs/tags/v1.2.3 --sha abc123 --published agent/build/fixtures/empty.txt | grep -q 'version: v1.2.3' && ( agent/build/publish-guard --ref refs/tags/v1.2.3 --sha abc123 --published agent/build/fixtures/published.txt > /tmp/ova-pub.out; test $? -ne 0 ) && ! grep -q 'publish: yes' /tmp/ova-pub.out && agent/build/publish-guard --ref refs/heads/nightly --sha abc123 --published agent/build/fixtures/empty.txt | grep -q 'version: 0.0.0-nightly.abc123'`
- [x] 3.2 Add `agent/build/docs-guard` using the same ref rules. A pull request prints `docs-publish: no`. Tag `v1.2.3` and branch `nightly` print `docs-publish: yes` and `packages: no`. Check: `agent/build/docs-guard --ref refs/pull/1/merge | grep -q 'docs-publish: no' && agent/build/docs-guard --ref refs/tags/v1.2.3 | grep -q 'packages: no' && agent/build/docs-guard --ref refs/heads/nightly | grep -q 'docs-publish: yes'`
- [x] 3.3 Add `agent/build/bom-plan`. For `--version v1.2.3` it lists `ova-core` and prints `depends: none`. Check: `agent/build/bom-plan --version v1.2.3 | grep -q 'ova-core' && agent/build/bom-plan --version v1.2.3 | grep -q 'depends: none'`

## 4. Workflows

- [x] 4.1 Add `.github/workflows/verify.yml`, `build.yml`, `docs.yml`, and `publish.yml`. `verify.yml` runs `agent/build/verify` and `agent/build/coverage-gate`. `docs.yml` is a separate file. `verify.yml` does not name a docs publish. `publish.yml` runs `agent/build/publish-guard` and does not trigger on `pull_request`. Check: `test -f .github/workflows/docs.yml && test -f .github/workflows/verify.yml && test -f .github/workflows/build.yml && test -f .github/workflows/publish.yml && ! grep -q 'docs-publish' .github/workflows/verify.yml && grep -q 'publish-guard' .github/workflows/publish.yml && ! grep -q 'pull_request' .github/workflows/publish.yml`

## 5. Integration

- [x] 5.1 Run the plan fixture, the coverage fixture, and the publish fixture. Confirm the commands do not write under `ova-core/`, `ova-clustering/`, `ova-persistence/`, or `ova-docs/`. Check: `agent/build/verify --print-plan --root agent/build/fixtures/tree --pin agent/build/fixtures/pin.yaml >/tmp/ova-plan.txt && echo -e 'ova-core 80\nova-clustering 80' | agent/build/coverage-gate && agent/build/publish-guard --ref refs/heads/main --sha abc123 --published agent/build/fixtures/empty.txt | grep -q 'publish: no' && test -z "$(git status --short -- ova-core ova-clustering ova-persistence ova-docs)"`

## Workflow follow-up

- Archive this change only after Review passes.
- Do not fill `agent/build/toolchain.yaml` with an invented image digest during archive.
