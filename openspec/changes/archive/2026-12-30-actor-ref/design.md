# Design

## Context

See proposal.md for why. The requirements are in `specs/actor-ref/spec.md`.

`ova-core/` is an empty library directory. The workspace member list does not include it. Blood's package guide requires a package name before check or build treats a directory as a package. No code standard in this change states a package name or a layout. Blood's concurrency guide has tasks and channels and no actor type. The mailbox and the dispatcher have no owner. This design does not invent an actor runtime, a package name, or a file layout.

## Goals / Non-Goals

**Goals:**

- Name the data shape, then the API.
- Keep the checkable statement of that shape in the one doc file the proposal names.
- Leave minting, the mailbox, and delivery unspecified.

**Non-Goals:**

- A Blood package name, a namespace, or a file layout.
- A bit representation for identity.
- Variance, a sender argument, or a conversion between message types.
- A test double that is a queue.

## Decisions

### Data shape

The shape comes before the API.

1. Instance identity. A value that names exactly one actor instance. It is equal only to an identity that names that same instance. It has no order. It is not a path, an address, a mailbox, a queue, or an actor system. The bit representation is not part of this capability.

2. Message type. One type parameter. The instance accepts a value of that type and no other. The parameter is invariant. Blood's language guide shows generics and does not show variance. This change does not invent variance. `narrow` and `unsafeUpcast` were not copied.

3. The reference. The pair of that identity and that message type. A caller holds the pair. The caller does not mint the identity and does not supply an implementation of the pair. It is a concrete value the library owns, not a trait or a service a caller implements. Blood has both structs and traits; a trait would be a user extension point, which the explore notes exclude.

Assumption: identity equality is same-instance versus different-instance. No ordering is added, because `Comparable` was not copied.

### API

The pair is named `ActorRef`. That is the Akka name the explore notes copied. It is not a package name.

The only operation is `tell`. The explore notes copied "tell is the send." It accepts one value of the message type and yields no reply. It takes no mailbox, path, timeout, sender, or system argument. The Scala `!` operator is not copied. Scala implicits are not ported, so there is no implicit sender.

No other operation. Creation, stopping, watching, path lookup, ask, routing, and a delivery contract are not operations of the reference.

Assumption: the operation is named `tell` rather than `send`, so the name matches the copied Akka page. The delivery contract stays with the later tell capability. This change does not implement that capability. `uses: none` is not a build order.

Assumption: a later placement of `tell` must not treat the message as discardable in order to avoid a mailbox. A drop, a dead letter, or an enqueue would specify a delivery contract this change does not own. No body is written here, so no such bound is written.

### Why the library source is not placed

Alternative considered: add a package whose name is the composition name `ova-core`, or a dotted name derived from it. Rejected. Deliberations say library ids are composition names, not Blood package names. The code standard does not state a name. Inventing one is forbidden.

Alternative considered: a trait the caller implements, so no library package is required. Rejected. Callers hold the reference. They do not implement it.

Alternative considered: `tell` enqueues on a channel. Rejected. That would invent a mailbox and assign the unresolved mailbox owner.

Alternative considered: a constructor so an example can mint a reference. Rejected. Creating an actor is spawn, which is out of scope. Callers do not mint identities.

This change therefore adds no source file and no package manifest under the library directory. The doc states the shape and the API in prose, including the phrases the spec checks. It uses the names `ActorRef` and `tell`. It does not state a package name or a file layout.

### Example program

Where an example program lives is not restated here. The existing plan printer lists each child of the examples directory as its own program and prints `depends: none`. This change adds one such program so the plan lists `program: actor-ref`. It does not add a package manifest, because that would require a package name this change must not invent. It does not name a library dependency.

Assumption: the program's plan name is `actor-ref`, the capability id. That is not a Blood package name.

### Doc file

Assumption: the one new doc file is `ova-docs/actor-ref.md`, as recorded in proposal.md. This design does not restate the docs standard. The rest of that tree is not a write target.

The doc states, in those words: "typed by the message type", "yields no reply", "another type is not a message", "does not touch the mailbox", "not a path", "valid only during", "after termination is not specified", "do not implement it", and "not operations of the reference". It does not use the words enqueue or dequeue.

### Akka page

Assumption: this design follows the explore notes. Those notes cite a page titled Akka 2.11.2; deliberations cite core 2.11.1. This design does not re-read the page and does not copy at-most-once, dead letters, path, `narrow`, `unsafeUpcast`, `Comparable`, `Serializable`, `RecipientRef`, an actor-system subclass, the `!` operator, or the mailbox-selector and resolver sidebar.

## Risks / Trade-offs

- [The spec describes a reference the library does not yet contain] → The checks read the doc. Source waits until the code standard states a package name and a layout. This change does not invent those.
- [A reader treats `tell` as delivery] → The doc states that the delivery contract and send after termination are not specified. `tell` accepts the message type and yields no reply. It does not enqueue, drop, or dead-letter.
- [The example does not compile a caller] → A compiling caller needs a package name the standards do not state. The example is listed as its own program. It does not invent a dependency name.
- [An invariant parameter blocks a later narrowing conversion] → `narrow` was not copied. A later capability can add a conversion only if that capability and the code standard both say so. This change does not add one.

## Migration Plan

Nothing is deployed. Rollback removes the doc file, the example program, and this change. There is no library source and no package name to retire.
