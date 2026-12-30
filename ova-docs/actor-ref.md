# Actor reference

A caller holds a reference to one actor instance. The reference is the pair of that instance's identity and one message type. The pair is named `ActorRef`. The caller holds the pair. The caller does not mint the identity. Callers do not implement it. `ActorRef` is a concrete value the library owns, not a trait or a service a caller implements, and not a user extension point.

## Identity

The identity names exactly one actor instance. It is equal only to an identity that names that same instance. It has no order. It is not a path, an address, a mailbox, a queue, or an actor system. A reference to a different instance is a different identity. The bit representation is not part of this capability.

## Message type

`ActorRef` is typed by the message type that instance accepts. The instance accepts a value of that type and no other. A value of another type is not a message for the reference. The type parameter is invariant. This capability does not add variance, a sender argument, or a conversion between message types.

## tell

The only operation is `tell`. `tell` accepts one value of the message type and yields no reply. It takes no mailbox, path, timeout, sender, or system argument. The caller does not touch the mailbox. The reference exposes no mailbox operation. `tell` does not drop or dead-letter. The delivery contract stays unspecified.

## Lifetime

The reference is valid only during that instance's lifetime. Send after termination is not specified.

## Absent operations

Creation, stopping, watching, path lookup, ask, routing, and a delivery contract are not operations of the reference.
