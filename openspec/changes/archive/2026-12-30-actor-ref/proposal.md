# Proposal

## Why

A caller needs a typed handle to one actor instance so it can send a message without touching that instance's mailbox. Path, spawn, the tell delivery contract, and the receptionist all name that handle, and none of them exist yet. This capability depends on none of them. The human accepted that analysis.

## What Changes

- Add the actor-ref contract. A caller holds a reference to one actor instance, typed by the message type that instance accepts, and sends through that reference.
- The caller does not touch the mailbox. The reference is that instance's identity and is valid only during that instance's lifetime. Callers hold the reference. They do not implement it. It is not a user extension point.
- Publish the contract as one new file, `ova-docs/actor-ref.md`.
- Add one example program under `ova-core-examples/` that the existing build lists as its own program.
- Do not add library source under `ova-core/`. The code standard states no package name and no layout. This change does not invent either.

No breaking changes. There is no existing reference API.

## Capabilities

### New Capabilities

- `actor-ref`: A caller holds a typed reference to one actor instance and sends through it without touching the mailbox.

### Modified Capabilities

None. The current specs are `artifact-publish`, `capability-pipeline`, `docs-check`, `module-allowlist`, `module-build`, and `toolchain-verify`. None of them state actor-reference behavior.

## Impact

- New capability spec `actor-ref`.
- The owning library directory is `ova-core/`, from `deliberations/libraries.md`. No source file is added there. `ova-core` stays a composition name, not a Blood package name.
- `ova-core-examples/` gains one example program. No neighboring example is compiled with it.
- `ova-docs/actor-ref.md` is the only new doc file. The rest of `ova-docs/` is not a write target.
- No other library. No edit to `deliberations/`, `agent/`, `workspace.blood`, or `openspec/config.yaml`.
- No mailbox, dispatcher, spawn, path, ask, or delivery implementation.

## Out of scope

- Creating, stopping, watching, or supervising an actor.
- Path, address, selection, receptionist, and location transparency.
- Ask, typed protocols, message adapters, stash, and routers.
- The tell delivery contract: at-most-once delivery, per-sender-receiver order, dead letters, and messages sent after termination.
- Serialization, remoting, and using an actor system as a reference.
- Mailbox configuration, the mailbox, and the dispatcher. Their owner is unresolved. This change does not assign one.
- Scala implicits, `java.io.Serializable`, `Comparable`, the `!` operator, `narrow`, `unsafeUpcast`, and `RecipientRef`.
- `uses: none` is not a build order. It does not pull another capability into this change.

## Assumptions

- The docs standard says the allowlist names one new file under `ova-docs/` and does not name the file. This change names `ova-docs/actor-ref.md`.
- The code standard states no package name and no layout. This change does not invent one, so it adds no library source and no Blood package name.
