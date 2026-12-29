# Proposal

## Why

The composition is on the GitHub Project as 117 issues, and the board has no implementation order. The human has now set that order from the top down: parent tasks first, then the children inside each parent. Until the board shows that order, the queue is still a flat pile of Todo items.

## What Changes

- Record the parent implementation order. `ova-docs` is not a parent in that order. Documentation is written while implementing each capability, not as its own module.
- Record the child order inside each parent. Inside one parent, a capability comes after the siblings it uses. Ties keep the order in `deliberations/libraries.md`. Uses that point at another parent do not reorder siblings. The parent order already placed that parent.
- Move the existing project items on organization project 1 into that order. Parent issues first, in the recorded sequence. Then each parent's children, in the recorded sequence.
- Park `unresolved` and `excluded` after the implementation parents. They are not implementation work. Park the existing `ova-docs` issue last. Do not close it and do not treat it as a work module.

## Capabilities

### New Capabilities

- None. `openspec list --specs` is empty. This change orders existing tickets. It does not change library behavior. `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

- None.

## Impact

- Issue positions on `khatam-ai` project 1, for issues already on `khatam-ai/ova`.
- No new issues, no new project fields, no new labels, no status changes, no Priority, no Effort.
- No library code. No edit to `serial-capability-pipeline`. That change is a runner. This change is the board order.
- `deliberations/` is the source of the capability records. This change does not re-decide the composition.

## Out of scope

- Implementing any capability.
- Choosing whether Blood or Ova owns the scheduler, the mailbox, or async completion.
- Choosing the first connector's external system.
- Adding Priority or Effort options, milestones, or estimates.
- Deleting `ova-docs/` or closing its issue.
- Phases, dates, and a leaf-selection predicate. The human rejected that predicate. Order is top-down, not "next ready leaf."
- Editing `serial-capability-pipeline`.
