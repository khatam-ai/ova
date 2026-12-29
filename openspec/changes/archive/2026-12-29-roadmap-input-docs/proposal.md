# Proposal

## Why

The human has decided that Ova is an opinionated actor toolkit for the Blood language, modeled on Akka. That decision is not written down as a composition: which libraries exist, and which capabilities each one owns. Without that composition, later progress checks and ordering have nothing stable to point at. This change writes that composition. It does not order the work.

## What Changes

- Add a top-level `deliberations/` directory for spec deliberations. It is not a library module and it is not `ova-docs/`.
- Add markdown there that states the product composition: libraries, the capabilities each library owns, capabilities whose owner is not yet decided, and named exclusions.
- The hierarchy is library, then capability. A library may name a parent library. This cut is flat: every library's parent is none.
- Record the human's product decision in those documents. This change does not make that decision. The human already made it.
- Mirror that composition onto the existing GitHub Project for this repository, as issues. The project configuration stays as it is.

## Capabilities

### New Capabilities

- None. `openspec list --specs` is empty. This change adds documentation only. Library capabilities are the subject of the documents, not OpenSpec behavior deltas. `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

- None.

## Impact

- New markdown under `deliberations/`.
- New issues on `khatam-ai/ova`, added to organization project 1 (`@wit3k's untitled project`). No new project fields, no new status values, no new labels except the existing `wontfix` on exclusions.
- No library code, no public API, no dependency, and no new module directory under the `ova-*` tree.
- `ova-core/`, `ova-clustering/`, `ova-persistence/`, and `ova-docs/` are named in the composition. Their contents are not changed.

## Out of scope

- Phases, build order, schedules, estimates, and milestones.
- Changing the GitHub Project's fields, status values, view, or sort. Priority and Effort stay empty because they have no options and would encode order or size.
- Implementing any capability or creating a library directory that is not already in the tree.
- Choosing whether Blood or Ova owns the scheduler, the mailbox, or async completion.
- Choosing which external system the first connector speaks to.
- A roadmap, including a "roadmap input" that smuggles order in through verdicts such as foundation, early, later, or ring.
- Language bindings, a classic untyped API, OSGi, a committed Alpakka-sized connector catalog, gRPC as a library, and transactions across actors.
- Translating the documents. They are English, matching the rest of the repo.
