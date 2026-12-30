# actor-ref Specification

## Purpose

Gives a caller a typed reference to one actor instance so the caller can send through it without touching the mailbox.

## Requirements

### Requirement: Caller holds a typed reference
The system SHALL give a caller a reference to one actor instance. That reference SHALL be typed by the single message type that instance accepts. Check: `grep -F -q 'typed by the message type' ova-docs/actor-ref.md`.

#### Scenario: One instance, one message type
- **WHEN** a caller holds a reference to one actor instance
- **THEN** that reference is typed by the message type that instance accepts, and `ova-docs/actor-ref.md` states that pairing

### Requirement: Send yields no reply
A caller SHALL send a message of the reference's message type through the reference. The send MUST NOT yield a reply value. Check: `grep -F -q 'yields no reply' ova-docs/actor-ref.md`.

#### Scenario: Send returns nothing
- **WHEN** a caller sends a message of the reference's message type through the reference
- **THEN** the send yields no reply, and `ova-docs/actor-ref.md` states that

### Requirement: A different type is not a message
A caller MUST NOT send a value of a different type through the reference. Check: `grep -F -q 'another type is not a message' ova-docs/actor-ref.md`.

#### Scenario: Wrong message type
- **WHEN** a caller attempts to send a value whose type is not the reference's message type
- **THEN** that value is not a message for the reference, and `ova-docs/actor-ref.md` states that

### Requirement: Caller does not touch the mailbox
A caller MUST send without touching the mailbox. The reference SHALL expose no mailbox operation. Check: `grep -F -q 'does not touch the mailbox' ova-docs/actor-ref.md` and `! grep -E -q 'enqueue|dequeue' ova-docs/actor-ref.md`.

#### Scenario: Send has no queue operation
- **WHEN** a caller sends through the reference
- **THEN** the caller does not touch the mailbox, and `ova-docs/actor-ref.md` names no enqueue or dequeue operation

### Requirement: Reference is the instance identity
The reference SHALL be the identity of that one instance. A reference to a different instance SHALL be a different identity. The reference MUST NOT be a path, an address, or an actor system. Check: `grep -F -q 'not a path' ova-docs/actor-ref.md`.

#### Scenario: Two instances
- **WHEN** a caller holds references to two actor instances
- **THEN** the references are different identities, neither is a path, an address, or an actor system, and `ova-docs/actor-ref.md` states that

### Requirement: Valid only during the instance lifetime
The reference SHALL be valid only during that instance's lifetime. This capability MUST NOT specify the result of a send after that lifetime ends. Check: `grep -F -q 'valid only during' ova-docs/actor-ref.md` and `grep -F -q 'after termination is not specified' ova-docs/actor-ref.md`.

#### Scenario: Lifetime bound
- **WHEN** a caller holds a reference to an actor instance
- **THEN** the reference is valid only during that instance's lifetime, and `ova-docs/actor-ref.md` states that send after termination is not specified

### Requirement: Callers do not implement the reference
A caller SHALL hold the reference and MUST NOT implement it. The reference MUST NOT be a user extension point. Check: `grep -F -q 'do not implement it' ova-docs/actor-ref.md`.

#### Scenario: Caller is not the implementation
- **WHEN** a caller holds a reference
- **THEN** the caller does not implement the reference, and `ova-docs/actor-ref.md` states that

### Requirement: Out-of-scope operations are absent
Creation, stopping, watching, path lookup, ask, routing, and a delivery contract MUST NOT be operations of the reference. Check: `grep -F -q 'not operations of the reference' ova-docs/actor-ref.md`.

#### Scenario: Surface is send only
- **WHEN** a caller looks for creation, stopping, watching, path lookup, ask, routing, or a delivery contract on the reference
- **THEN** those are not operations of the reference, and `ova-docs/actor-ref.md` states that
