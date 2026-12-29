# Unresolved

These records have no library owner. Do not assign one here.

## `dispatcher`

- Candidates: ova-core, Blood runtime
- Statement: Something runs mailbox processing for each actor.
- Note: The capability is required. The owner is not known, because no public Blood specification was found.

## `mailbox`

- Candidates: ova-core, Blood runtime
- Statement: Each actor has its own queue, processed one message at a time.
- Note: Same candidates as dispatcher.

## `bounded-mailbox`

- Candidates: ova-core, Blood runtime
- Statement: A full mailbox is a defined failure, not an unbounded leak.
- Note: Follows the mailbox owner. The first policy can be reject and dead-letter. That policy is not a reason to assign the owner.

## `pipe-to`

- Candidates: ova-core, absent
- Statement: An async result is delivered back into the actor's mailbox as a message.
- Note: In the product if Blood has async work outside the actor. Absent if all effects are already messages. Akka calls this pipeTo.
