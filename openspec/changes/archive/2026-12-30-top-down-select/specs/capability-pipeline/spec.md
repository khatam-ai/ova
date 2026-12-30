# Spec Delta

## MODIFIED Requirements

### Requirement: Selection waits when no leaf is eligible
The conductor SHALL start no stage when the board has no remaining implementation leaf. A remaining leaf is not Done, not a library header, not `unresolved`, not an exclusion, and not labeled `wontfix`. Priority and the queue predicate SHALL NOT decide eligibility. Check: a dry run whose first leaf has unset Priority and an empty predicate writes that ticket and does not write `stage: waiting`.

#### Scenario: Empty queue
- **WHEN** the conductor asks for the next capability and the fixture has no remaining implementation leaf
- **THEN** the state file records `stage: waiting` and no directory is created under `openspec/changes/`

#### Scenario: Missing priority
- **WHEN** the first remaining leaf has unset Priority and the predicate slot is empty
- **THEN** the conductor selects that leaf and does not record `stage: waiting`

## ADDED Requirements

### Requirement: Selection follows board order
The conductor SHALL select the first remaining implementation leaf in project item order. It SHALL NOT skip that leaf because a later leaf has Priority set. Check: a fixture ordered `actor-ref` then `actor-path`, both Todo, selects `actor-ref`.

#### Scenario: First child of the first parent
- **WHEN** the fixture order is `ova-core`, then `actor-ref`, then `actor-path`, and both children are Todo
- **THEN** the dry run selects `actor-ref` and does not select `actor-path`
