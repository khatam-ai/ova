# Tasks

## 1. Record the existing language decision

- [x] 1.1 Replace the "language not chosen" sentences in `AGENTS.md`, `README.md`, and `openspec/config.yaml` with a citation of `deliberations/README.md`: Ova is an opinionated actor toolkit for the Blood language, modeled on Akka. State that agents must not invent Blood's runtime, package names, or layout. Check: `! grep -n 'not chosen' AGENTS.md README.md openspec/config.yaml && grep -q 'Blood language' AGENTS.md README.md openspec/config.yaml && grep -q 'do not invent' AGENTS.md`
- [x] 1.2 Remove the config rule that tells a change not to pick the library language. Keep a rule that forbids inventing Blood runtime ownership. Check: `grep -q 'Blood' openspec/config.yaml && ! grep -q 'Do not pick a library language' openspec/config.yaml`

## 2. Living standards stubs

- [x] 2.1 Create `agent/standards/code.md`, `agent/standards/examples.md`, and `agent/standards/docs.md`. Each file says the human owns it, agents must not invent a rule while it has none, and a capability change must not copy the file into its design. `examples.md` names the sibling `<library>-examples/` directory. `docs.md` names one new file under `ova-docs/`, not the whole tree. Check: `for f in code examples docs; do test -f agent/standards/$f.md && grep -q 'human owns' agent/standards/$f.md; done && grep -q '<library>-examples/' agent/standards/examples.md && grep -q 'ova-docs/' agent/standards/docs.md && ! grep -q 'entire ova-docs' agent/standards/docs.md`

## 3. Pipeline data and stage prompts

- [x] 3.1 Create `agent/pipeline/state.yaml` with `ticket: null`, `change: null`, `stage: waiting`, and `verdict: null`, in that order. Check: `python3 -c "import pathlib; t=pathlib.Path('agent/pipeline/state.yaml').read_text().splitlines(); assert [l.split(':')[0] for l in t if l.strip()]==['ticket','change','stage','verdict']; assert 'stage: waiting' in t"`
- [x] 3.2 Create `agent/pipeline.md` with an empty queue-predicate slot and the stage table from `design.md` (stage, thinking, tools, reads), including the note that an empty predicate means wait and that the conductor spawns every stage. Check: `grep -q 'queue predicate' agent/pipeline.md && for s in select analyze explore propose plan-review implement code-review archive land; do grep -q "$s" agent/pipeline.md; done && grep -q 'minimal' agent/pipeline.md && grep -q 'fresh' agent/pipeline.md`
- [x] 3.3 Add or rewrite `agent/roles/<stage>.md` for each stage in that table. Each file is the spawn task text, tells the stage not to raise thinking, and names only the reads from the table. Rewrite `agent/roles/spec.md`, `implement.md`, and `review.md` so they are not instructions to open three long-lived sessions. Check: `for s in select analyze explore propose plan-review implement code-review archive land; do test -f agent/roles/$s.md && grep -q 'do not raise thinking' agent/roles/$s.md; done && ! grep -q 'Start three sessions' agent/roles/*.md AGENTS.md`

## 4. Allowlist check

- [x] 4.1 Add `agent/pipeline/check-allowlist` and a fixture pair under `agent/pipeline/fixtures/`: an `ova-core` allowlist that includes `ova-core/` and omits `ova-clustering/`, a passing path list, and a failing path list that contains `ova-clustering/foo.blood`. The script reads `allow.txt` and a path list, exits 0 only when every path is under a prefix, and prints offending paths on failure. Check: `agent/pipeline/check-allowlist --allow agent/pipeline/fixtures/ova-core-allow.txt --paths agent/pipeline/fixtures/pass.txt && ! agent/pipeline/check-allowlist --allow agent/pipeline/fixtures/ova-core-allow.txt --paths agent/pipeline/fixtures/fail.txt`
- [x] 4.2 Document in `agent/pipeline.md` that implement must not edit `allow.txt`, and that a missing prefix returns the stage to `plan-review`. Check: `grep -q 'plan-review' agent/pipeline.md && grep -q 'allow.txt' agent/pipeline.md`

## 5. Selection dry run

- [x] 5.1 Add `agent/pipeline/select-dry-run` that reads a fixture of project items and writes the next state fields to stdout. A fixture with only a library header, `unresolved`, and a `wontfix` item prints `stage: waiting` and no change name. A fixture with an unfinished `change` does not replace that change when another leaf is eligible. Check: `agent/pipeline/select-dry-run --items agent/pipeline/fixtures/none-eligible.yaml | grep -q 'stage: waiting'`
- [x] 5.2 Add a fixture where analysis exists and acceptance does not, and verify the dry run does not print a new change name. Check: `agent/pipeline/select-dry-run --items agent/pipeline/fixtures/unaccepted.yaml | grep -q 'stage: analysis' && ! agent/pipeline/select-dry-run --items agent/pipeline/fixtures/unaccepted.yaml | grep -q 'change: actor-ref'`

## 6. Land target

- [x] 6.1 Create local branch `nightly` from current `main` if it does not already exist. Do not rebase or merge any other branch. Check: `git rev-parse --verify nightly && git merge-base --is-ancestor main nightly`
- [x] 6.2 Push `nightly` to `origin` with the HTTPS credential, without force. Check: `git ls-remote --heads origin nightly | grep -q refs/heads/nightly`

## 7. Integration

- [x] 7.1 Run the allowlist fixture and the selection fixture in one sequence and confirm neither writes under `ova-core/`, `ova-clustering/`, `ova-persistence/`, or `ova-docs/`. Check: `agent/pipeline/check-allowlist --allow agent/pipeline/fixtures/ova-core-allow.txt --paths agent/pipeline/fixtures/pass.txt && agent/pipeline/select-dry-run --items agent/pipeline/fixtures/none-eligible.yaml | grep -q 'stage: waiting' && test -z "$(git status --short -- ova-core ova-clustering ova-persistence ova-docs)"`

## Workflow follow-up

- Archive this change only after Review passes.
- Do not start a library capability change as part of that archive.
