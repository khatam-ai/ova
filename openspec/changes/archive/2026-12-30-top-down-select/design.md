# Design

## Context

See proposal.md for why. `agent/pipeline/select-dry-run` sets `predicate = ""` and then always waits. `agent/pipeline.md` tells the conductor to wait while that slot is empty. The board order is the one recorded in `openspec/changes/archive/2026-12-30-implementation-order/design.md` and already applied to project 1. This change does not recompute it.

## Goals / Non-Goals

**Goals:**

- Name the fixture fields the dry run reads, then the rule that picks one item.
- Leave the accept gate and the one-change rule as they are.

**Non-Goals:**

- A live GitHub call inside the dry run. The dry run reads a fixture. The conductor role text tells select to read the project in that same order.

## Decisions

### Fixture item

Fields, in order: `id`, `kind`, `status`, `priority`, `labels`.

`kind` is `header`, `leaf`, `unresolved`, or `exclusion`. `status` is `Todo` or `Done`. `priority` may be `null`. `labels` may include `wontfix`. File order is the board order.

### Pick rule

Walk the items from top to bottom. Skip a header, an unresolved record, an exclusion, a `wontfix` label, and a Done item. The first remaining leaf is the selection. Write `ticket` as that item's id, `stage: analysis`, `change: null`. If none remain, write `stage: waiting` and `ticket: null`.

Do not read the queue predicate. Do not require Priority.

An unfinished `change` in the state file still wins. The dry run prints that state unchanged.

### Pipeline text

Delete the sentence that an empty predicate means wait. Say the conductor takes the first remaining leaf in project order. The predicate slot may stay in the file, empty, and unused.

## Risks / Trade-offs

- [A later ticket is more urgent] → The human moves it up the board. The conductor does not grow a second sort.
- [The dry run and the live board diverge] → The role text says live select uses project item order, the same rule as the fixture. This change does not add a GitHub client to the dry run.

## Migration Plan

Change the dry run and the pipeline sentence. Existing fixtures that expected a wait on an eligible leaf must be updated so the check matches the new rule. Rollback is restoring the empty-predicate wait.

## Open Questions

None.
