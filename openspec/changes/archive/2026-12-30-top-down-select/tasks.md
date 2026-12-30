# Tasks

## 1. Selector

- [x] 1.1 Change `agent/pipeline/select-dry-run` so file order is the board order. Skip `header`, `unresolved`, `exclusion`, `wontfix`, and `Done`. Select the first remaining leaf even when `priority` is null. Write `stage: analysis` and `change: null`. If none remain, write `stage: waiting`. Do not read the queue predicate. An unfinished `change` in the state still wins. Check: `agent/pipeline/select-dry-run --items agent/pipeline/fixtures/first-leaf.yaml | grep -q 'ticket: actor-ref' && agent/pipeline/select-dry-run --items agent/pipeline/fixtures/first-leaf.yaml | grep -q 'stage: analysis'`
- [x] 1.2 Add `agent/pipeline/fixtures/first-leaf.yaml` with `ova-core` as a header, then `actor-ref` and `actor-path` as Todo leaves, both with `priority: null`. Add `agent/pipeline/fixtures/none-remaining.yaml` with only a header, `unresolved`, and a `wontfix` item. Check: `agent/pipeline/select-dry-run --items agent/pipeline/fixtures/none-remaining.yaml | grep -q 'stage: waiting' && ! agent/pipeline/select-dry-run --items agent/pipeline/fixtures/first-leaf.yaml | grep -q 'ticket: actor-path'`

## 2. Conductor text

- [x] 2.1 Remove the wait-on-empty-predicate rule from `agent/pipeline.md`. State that select takes the first remaining leaf in project order and does not require Priority. Check: `! grep -q 'empty queue predicate means wait' agent/pipeline.md && grep -q 'project order' agent/pipeline.md`
- [x] 2.2 Update `agent/roles/select.md` so it reads project item order and does not wait on the predicate slot. Check: `grep -q 'project order' agent/roles/select.md && ! grep -q 'queue predicate' agent/roles/select.md`

## Workflow follow-up

- Archive this change only after Review passes.
- Do not start `actor-ref` as part of that archive.
