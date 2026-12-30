# Proposal

## Why

The conductor waits because `agent/pipeline.md` has an empty queue predicate. That slot was never filled. The human later rejected a leaf predicate. Order is top-down on the GitHub project: parents, then children. The conductor does not read that order, so starting it does nothing.

## What Changes

- Select the first remaining implementation leaf in board order. Do not require Priority or a queue mark.
- Keep skipping library headers, `unresolved`, `excluded`, and items labeled `wontfix`.
- Keep the human accept gate. Selection does not create a change.
- Remove the empty-predicate wait from `agent/pipeline.md` and from `agent/pipeline/select-dry-run`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `capability-pipeline`: Eligibility is board order, not Priority and not the queue predicate.

## Impact

- `agent/pipeline.md`, `agent/pipeline/select-dry-run`, and the fixtures under `agent/pipeline/fixtures/`.
- No library code. No edit to the GitHub project. The order is already there.
- No edit to `dev-toolchain`.

## Out of scope

- Implementing `actor-ref` or any other capability.
- Adding a Priority option, a label, or a new project field.
- Reordering the board.
- Starting the conductor from this change. Apply only changes the selector.
