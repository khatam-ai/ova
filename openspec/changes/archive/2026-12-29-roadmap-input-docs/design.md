# Design

## Context

See proposal.md for why this change exists. The tree has empty library directories `ova-core/`, `ova-clustering/`, `ova-persistence/`, and `ova-docs/`, plus example directories. There is no library code. `ova-clustering` means an actor-cluster library, not data clustering.

`ova-docs/` is a product directory. Spec deliberations do not go there. The human asked for a separate directory so deliberations do not mix with project files.

Sources the documents must cite, already read:

- Akka Dependencies 26.11.3, core 2.11.1, at `https://doc.akka.io/libraries/akka-dependencies/current/`, and the overview page beside it.
- Alpakka 11.0.2 connector index.
- Apache Pekko current docs table of contents. Same module map as Akka, Apache license.
- Microsoft Orleans overview: grains, silos, persistence, timers, reminders, streams, transactions, placement, dashboard.
- Proto.Actor docs navigation: Actors, Remote, Cluster, Observability, Persistence, Testing. Go and .NET.
- Akka.NET getting-started navigation: remoting, clustering, sharding, persistence, health, OpenTelemetry.
- No public Blood specification was found. The documents must not invent Blood's runtime.

## Goals / Non-Goals

**Goals:**

- Define the record shape, then the files that render it.
- Give implementation a closed composition so it writes documents instead of re-deciding the set.
- Keep the result usable as a checklist later, without stating an order.

**Non-Goals:**

- Any field, file, or sentence whose job is to say what comes first.
- Creating library directories.
- Deciding unresolved owners.

## Decisions

### 1. Record shape, before any file layout

Three record kinds. Documents render records. They do not invent fields.

Library:

| Field | Shape |
| --- | --- |
| id | kebab-case, unique |
| parent | `none`, or another library id |
| directory | existing repo path, or `not in tree` |
| statement | one sentence: what this library is in the product |

Capability:

| Field | Shape |
| --- | --- |
| id | kebab-case, unique |
| library | a library id |
| akka | Akka or competitor name, `gap`, or `none` |
| uses | other capability ids this one refers to, or none |
| statement | one sentence a user or operator can rely on |
| note | only when the sentence needs a constraint |

`uses` is a structural reference. It is not a build order. `README.md` must say that in those words.

Unresolved:

| Field | Shape |
| --- | --- |
| id | kebab-case, unique, not also a capability id |
| candidates | library ids, or `Blood runtime` when the candidate is outside Ova |
| statement | one sentence |
| note | why it is not assigned |

Exclusion:

| Field | Shape |
| --- | --- |
| id | kebab-case, unique |
| akka | name, `gap`, or `none` |
| statement | one sentence: what the product does not contain |
| why | one sentence |

An id appears in exactly one of capability, unresolved, or exclusion.

### 2. Files, after the shape

All under `deliberations/`, at the repo root. English. No library code beside them.

| File | Renders |
| --- | --- |
| `README.md` | What this directory is, the record shape, the rule that `uses` is not an order, and the sources |
| `libraries.md` | Every library, then every capability it owns |
| `unresolved.md` | Every unresolved record |
| `excluded.md` | Every exclusion |

Alternative considered: `ova-docs/`. Rejected. That directory is a product module. The human asked for a separate catalog so deliberations do not mix with project files. Alternative considered: one file. Rejected. A later checklist needs to cite a library, an unresolved owner, and an exclusion separately. Alternative considered: one file per capability. Rejected. This is a composition, not a documentation site.

### 3. Hierarchy

The shape allows a library to name a parent. This cut does not use that. Every library's parent is `none`. Child libraries are a later edit to this composition, not a schedule. `libraries.md` must say that once.

Working library ids are the composition. They are not a naming decision for Blood packages. `README.md` must say that once. Do not create the directories marked `not in tree`.

### 4. What is in the product, and what is not

HTTP is in the product. It is a protocol, not a language binding. gRPC is an exclusion: it is the usual bridge to other languages, which the human ruled out.

Observability capabilities are in the product, on `ova-telemetry` and `ova-management`. A separately licensed telemetry product is an exclusion.

Virtual actors are an exclusion. The template is Akka's explicit spawn and stop. Orleans grains and Proto.Actor virtual actors are the alternative, named so they are not slipped in later as a library.

Ambitious capabilities (multi-region cluster, replicated event sourcing, workflows, durable reminders, resource-aware placement, dashboard) are in the composition. They are not a later phase. They have libraries. Order is not this document's job.

### 5. Akka crosswalk

Each capability and exclusion carries an `akka` field. `libraries.md` does not also contain a phase map. Pekko is one paragraph in `README.md`: same map, Apache license. Orleans, Proto.Actor, and Akka.NET are one paragraph each, only to justify gaps and exclusions. The Alpakka long tail is the exclusion `connector-catalog`, not one row per connector.

## Libraries

Implementation copies these into `libraries.md`. It may tighten a sentence. It must not add, drop, move, or re-parent a record.

### `ova-core`

- Parent: none
- Directory: `ova-core/`
- Statement: Local actor runtime: identity, lifecycle, messaging, supervision, and the process-local contracts other libraries sit on.

#### `actor-ref`

- Akka: ActorRef
- Uses: none
- Statement: A caller holds a typed reference and sends to it without touching the mailbox.

#### `actor-path`

- Akka: ActorPath
- Uses: actor-ref
- Statement: A hierarchical name locates an actor under a guardian.

#### `actor-address`

- Akka: Address
- Uses: actor-path
- Statement: An address adds system and node identity so the path type does not change when another library delivers remotely.

#### `location-transparency`

- Akka: location transparency
- Uses: actor-address
- Statement: Tell and ask keep the same shape for a local and a remote target.

#### `receptionist`

- Akka: Receptionist
- Uses: actor-ref
- Statement: A local registry maps a typed key to actor refs.

#### `actor-selection`

- Akka: actorSelection
- Uses: actor-path
- Statement: Path lookup exists, and it is not the primary API.
- Note: Typed actors prefer refs and the receptionist.

#### `spawn`

- Akka: spawn
- Uses: actor-ref
- Statement: A behavior creates a child it owns.

#### `stop`

- Akka: stop
- Uses: spawn
- Statement: An actor stops itself or a child it owns. Further messages become dead letters.

#### `watch`

- Akka: watch / Terminated
- Uses: stop
- Statement: An actor observes another actor's termination.

#### `lifecycle-signals`

- Akka: pre-start / post-stop
- Uses: spawn
- Statement: A behavior receives start and stop signals.

#### `actor-system`

- Akka: ActorSystem
- Uses: spawn
- Statement: One system root owns guardians, config, and shutdown.

#### `coordinated-shutdown`

- Akka: CoordinatedShutdown
- Uses: actor-system
- Statement: Shutdown runs named phases that other libraries may register work into.
- Note: The phase list is a hook on this library. Which libraries register work is their own capabilities, not an order.

#### `tell`

- Akka: tell
- Uses: actor-ref
- Statement: Send does not wait for a reply.
- Note: Forward is a pattern on tell, not a capability.

#### `ask`

- Akka: ask
- Uses: tell
- Statement: A request carries a timeout and expects one reply.

#### `typed-protocol`

- Akka: typed Behavior
- Uses: tell
- Statement: Each behavior accepts a closed set of messages. There is no untyped public inbox.
- Note: The envelope must be able to carry opaque correlation context.

#### `message-adapter`

- Akka: message adapter
- Uses: typed-protocol
- Statement: A parent maps a child protocol into its own protocol.

#### `stash`

- Akka: stash
- Uses: typed-protocol
- Statement: A behavior buffers messages it cannot handle yet, then restores them in order.

#### `dead-letters`

- Akka: dead letters
- Uses: tell
- Statement: A message to a stopped or missing actor is observable.

#### `delivery-contract`

- Akka: message delivery reliability
- Uses: tell
- Statement: Default delivery is at-most-once, order is per sender-receiver pair, and there is no global order.

#### `supervision`

- Akka: supervisor strategy
- Uses: spawn
- Statement: A parent handles child failure by restart, stop, or escalate.
- Note: Resume is not a public strategy. Typed behaviors do not mutate in place.

#### `backoff-restart`

- Akka: BackoffSupervisor
- Uses: supervision
- Statement: A restarting child delays and backs off, so a crash loop cannot pin the processor.

#### `isolation`

- Akka: actor isolation
- Uses: supervision
- Statement: An actor does not share mutable state with another actor.
- Note: A contract this composition states. Not a proof of Blood's memory model.

#### `timers`

- Akka: Timers
- Uses: typed-protocol
- Statement: An actor schedules a message to itself and cancels it. The timer does not survive process death.

#### `test-time-control`

- Akka: testkit manual time
- Uses: timers
- Statement: A test advances actor timers without sleeping.

#### `behavior-switch`

- Akka: become
- Uses: typed-protocol
- Statement: The next behavior is the state machine. A separate state-machine library is not in the composition.

#### `routers`

- Akka: routers
- Uses: spawn
- Statement: Pool and group routers fan out locally.
- Note: Scatter-gather and tail-chopping are router strategies, not capabilities. Cluster fan-out is sharding or cluster pub-sub.

#### `local-event-stream`

- Akka: EventStream
- Uses: actor-system
- Statement: Process-local pub-sub carries system events and dead letters.

#### `circuit-breaker`

- Akka: CircuitBreaker
- Uses: ask
- Statement: A utility opens after repeated failures and rejects new calls until it closes.
- Note: A utility in this library, not an actor primitive.

#### `priority-mailbox`

- Akka: priority mailbox
- Uses: none
- Statement: A defined subset of messages can jump an actor's queue.
- Note: Uses the mailbox, whose owner is unresolved. The capability stays here as a contract on whatever queue the actor has. System messages are not this capability.

#### `serialization`

- Akka: serialization
- Uses: typed-protocol
- Statement: A serializer SPI takes a manifest and a version. One local format is enough for the SPI to be real.
- Note: An allowlist is part of this capability. A serializer must not load a type named by the payload. The format itself may be Blood's. The SPI is this library's.

#### `schema-evolution`

- Akka: schema evolution
- Uses: serialization
- Statement: A message type can gain fields without making older bytes unreadable.

#### `config`

- Akka: config
- Uses: actor-system
- Statement: Configuration is hierarchical, and each library ships reference defaults.

#### `logging`

- Akka: logging
- Uses: actor-system
- Statement: Actors log through a facade.
- Note: SLF4J is a JVM binding. It is not the API.

#### `actor-testkit`

- Akka: actor testkit
- Uses: tell, test-time-control
- Statement: A test spawns a behavior, sends a message, and asserts the reply.

### `ova-stream`

- Parent: none
- Directory: not in tree
- Statement: Backpressured streams, and the stream edges other libraries use for IO and delivery across nodes.

#### `streams`

- Akka: Akka Streams
- Uses: actor-system
- Statement: Source, flow, and sink run with backpressure.

#### `stream-graphs`

- Akka: graphs
- Uses: streams
- Statement: Fan-in and fan-out use explicit junctions.

#### `actor-stream-interop`

- Akka: actor interop
- Uses: streams, actor-ref
- Statement: An actor can be a source or a sink.

#### `stream-io`

- Akka: stream IO
- Uses: streams
- Statement: File and byte-stream endpoints are streams, not a second IO model.
- Note: If Blood already has async IO, this capability adapts it. It does not add a parallel stack.

#### `stream-refs`

- Akka: StreamRefs
- Uses: streams, remote-transport
- Statement: A stream can cross a node boundary without a custom framing protocol.

#### `stream-testkit`

- Akka: stream testkit
- Uses: streams
- Statement: A test asserts a stream's outputs, including backpressure.

### `ova-clustering`

- Parent: none
- Directory: `ova-clustering/`
- Statement: Node-to-node delivery, membership, placement, and the small distributed data tools that sit on membership.

#### `remote-transport`

- Akka: akka-remote / Artery
- Uses: actor-address, serialization
- Statement: Nodes exchange actor messages over a dedicated transport.
- Note: Classic remoting is not copied. Pekko marks it deprecated. The protocol has a slot for node identity so authentication does not break the wire format.

#### `remote-deploy`

- Akka: remote deployment
- Uses: remote-transport, spawn
- Statement: A parent can spawn a child on a named node.
- Note: Sharding is the placement model for entity-keyed actors. This capability is not that model.

#### `node-security`

- Akka: remote security
- Uses: remote-transport
- Statement: Nodes authenticate each other. TLS is the expected mechanism.

#### `membership`

- Akka: Cluster
- Uses: remote-transport
- Statement: Nodes join, become up, leave, go unreachable, and go down, with no single coordinator.
- Note: Gossip is the dissemination mechanism, not a capability.

#### `failure-detector`

- Akka: phi accrual failure detector
- Uses: membership
- Statement: Suspicion marks a node unreachable. Only an explicit decision marks it down.

#### `split-brain-resolution`

- Akka: split brain resolver
- Uses: failure-detector
- Statement: A partitioned cluster has one documented downing strategy.

#### `cluster-roles`

- Akka: cluster roles
- Uses: membership
- Statement: A node advertises roles, and placement can require one.

#### `discovery`

- Akka: akka-discovery
- Uses: membership
- Statement: Contact points come from config or DNS.
- Note: Kubernetes API discovery is a method on this capability, not another capability.

#### `graceful-leave`

- Akka: cluster leave
- Uses: membership, coordinated-shutdown
- Statement: A node hands off work, leaves, and then the process exits.

#### `cluster-client`

- Akka: Cluster Client
- Uses: membership
- Statement: A process outside the cluster can address actors inside it.

#### `rolling-upgrade`

- Akka: rolling update
- Uses: membership, schema-evolution
- Statement: Two adjacent versions of the libraries can sit in one cluster during an upgrade.
- Note: The compatibility rule is not part of this composition.

#### `multi-dc`

- Akka: Distributed Cluster
- Uses: membership, replicated-event-sourcing
- Statement: One logical service spans regions.

#### `sharding`

- Akka: Cluster Sharding
- Uses: membership
- Statement: An entity id resolves to one actor somewhere in the cluster.

#### `shard-allocation`

- Akka: allocation strategy
- Uses: sharding
- Statement: One documented strategy places shards.

#### `remember-entities`

- Akka: remember entities
- Uses: sharding, event-sourcing
- Statement: Entities come back after rebalance or node loss.

#### `singleton`

- Akka: Cluster Singleton
- Uses: membership, leases
- Statement: At most one instance of a named actor runs in the cluster.

#### `sharded-daemon`

- Akka: ShardedDaemonProcess
- Uses: sharding
- Statement: A fixed number of workers runs, not one actor per entity id.

#### `resource-aware-placement`

- Akka: gap
- Uses: shard-allocation
- Statement: Placement can consider CPU and memory.
- Note: Orleans placement. Akka's first allocation strategy does not do this. The capability is still in this library.

#### `cluster-pubsub`

- Akka: distributed pub-sub
- Uses: membership
- Statement: A publish reaches subscribers on other nodes.

#### `distributed-data`

- Akka: Distributed Data
- Uses: membership
- Statement: CRDTs replicate small, eventually consistent data with low latency.
- Note: Not the public API of shard allocation.

#### `leases`

- Akka: akka-coordination
- Uses: membership
- Statement: A lease protects exclusive work across a partition.

#### `passivation`

- Akka: passivation
- Uses: stop, sharding
- Statement: An idle entity stops and can be restored from events or durable state.

#### `multi-node-testkit`

- Akka: multi-node testkit
- Uses: membership
- Statement: A test forms more than one node in one run.

### `ova-persistence`

- Parent: none
- Directory: `ova-persistence/`
- Statement: Journals, event sourcing, durable state, and the query surface other libraries read.

#### `journal-spi`

- Akka: persistence plugin SPI and TCK
- Uses: serialization
- Statement: A journal plugin passes a TCK. This library does not embed a database.

#### `event-sourcing`

- Akka: EventSourcedBehavior
- Uses: journal-spi
- Statement: State is a fold of persisted events and is recovered by replay.

#### `snapshots`

- Akka: snapshot store
- Uses: event-sourcing
- Statement: Recovery can start from a snapshot instead of the first event.

#### `durable-state`

- Akka: DurableStateBehavior
- Uses: journal-spi
- Statement: An actor persists its latest state without an event log.
- Note: Same plugin family as the journal, different behavior.

#### `persistence-query`

- Akka: Persistence Query
- Uses: event-sourcing
- Statement: A consumer reads a journal as a stream of events by offset.

#### `event-tags`

- Akka: event tags
- Uses: event-sourcing
- Statement: An event can be tagged for a consumer.

#### `event-retention`

- Akka: delete events
- Uses: persistence-query
- Statement: Old events can be deleted under a documented rule.

#### `replicated-event-sourcing`

- Akka: Replicated Event Sourcing
- Uses: event-sourcing, multi-dc
- Statement: The same entity can accept writes in more than one region.

#### `reference-journal`

- Akka: gap
- Uses: journal-spi
- Statement: One local journal ships with the SPI so a plugin can be exercised without a database.
- Note: Akka ships Cassandra, JDBC, R2DBC, and DynamoDB as peer plugins. This composition does not. A production plugin is a later composition edit, not a library in this cut.

#### `durable-reminders`

- Akka: gap
- Uses: timers, durable-state
- Statement: A timer fires after restart and passivation.
- Note: Orleans reminders. Akka timers do not do this.

#### `reliable-delivery`

- Akka: reliable delivery / AtLeastOnceDelivery
- Uses: delivery-contract, event-sourcing
- Statement: A named mechanism retries until the receiver confirms. It is not the default delivery.
- Note: Akka splits a cluster tool and a persistence tool. One capability covers both. It lives here because the durable form is the one that counts.

#### `persistence-testkit`

- Akka: persistence testkit
- Uses: event-sourcing
- Statement: A test recovers an event-sourced behavior without a real database.

### `ova-projection`

- Parent: none
- Directory: not in tree
- Statement: Read-side consumers that store an offset and retry. Not the journal, and not a workflow.

#### `projections`

- Akka: Akka Projections
- Uses: persistence-query, streams, offset-store
- Statement: A consumer reads a source, stores an offset, and retries.

#### `offset-store`

- Akka: projection offset store
- Uses: projections
- Statement: Offset storage is an SPI.
- Note: Exactly-once is a property of a particular store, not a promise of the SPI.

### `ova-http`

- Parent: none
- Directory: not in tree
- Statement: Streaming HTTP server and client. A protocol library, not a language binding.

#### `http-server`

- Akka: Akka HTTP server
- Uses: streams
- Statement: A streaming HTTP server terminates requests in the process.

#### `http-client`

- Akka: Akka HTTP client
- Uses: streams
- Statement: A streaming HTTP client issues requests.

#### `marshalling`

- Akka: HTTP marshalling
- Uses: http-server
- Statement: A format plugs into HTTP. Jackson, Spray JSON, and XML are not libraries.

#### `websockets`

- Akka: WebSocket
- Uses: http-server
- Statement: A connection can upgrade to a bidirectional stream of messages.

### `ova-management`

- Parent: none
- Directory: not in tree
- Statement: Process and cluster operations: forming a cluster, health, and diagnostics.

#### `cluster-bootstrap`

- Akka: cluster bootstrap
- Uses: discovery, membership
- Statement: A cluster can form without a hand-maintained seed list.

#### `health`

- Akka: Akka Management
- Uses: actor-system
- Statement: A process exposes liveness and readiness. Readiness can include cluster membership.

#### `diagnostics`

- Akka: Akka Diagnostics
- Uses: config
- Statement: A config checker and a processor-starvation warning run in the process.
- Note: The processor is the unresolved dispatcher. The warning stays in this library.

### `ova-telemetry`

- Parent: none
- Directory: not in tree
- Statement: First-party metrics, traces, and an operator view. Not a separately licensed product.

#### `metrics`

- Akka: cluster metrics
- Uses: actor-system
- Statement: Mailboxes, actors, and cluster membership expose counters and histograms.

#### `tracing`

- Akka: gap
- Uses: metrics, typed-protocol
- Statement: A trace can follow one logical operation across actors.
- Note: Akka.NET documents OpenTelemetry. Akka's equivalent depth on the dependencies page is the commercial Insights product, which is excluded.

#### `dashboard`

- Akka: gap
- Uses: metrics, health
- Statement: An operator can see nodes and entities from this library.
- Note: Orleans 10 ships a dashboard. Akka does not, on the page that was read.

### `ova-connectors`

- Parent: none
- Directory: not in tree
- Statement: The connector SPI and one first connector. Not a catalog.

#### `connector-spi`

- Akka: Alpakka
- Uses: streams
- Statement: A connector is a stream source or sink plus a client, behind a small SPI.

#### `first-connector`

- Akka: Alpakka Kafka, or a SQL connector
- Uses: connector-spi
- Statement: The composition includes one connector to an external system.
- Note: The system is not chosen. Kafka and one SQL store are the two candidates. Choosing is not this change.

### `ova-workflow`

- Parent: none
- Directory: not in tree
- Statement: Durable multi-step processes. Not a projection.

#### `workflows`

- Akka: gap
- Uses: durable-reminders, event-sourcing
- Statement: A multi-step process survives restarts and records each step.
- Note: Temporal-shaped. Projections do not cover this.

### `ova-docs`

- Parent: none
- Directory: `ova-docs/`
- Statement: User-facing documentation of the libraries. No actor capabilities. Not the deliberations directory.

## Unresolved

Implementation copies these into `unresolved.md`. It must not assign an owner.

### `dispatcher`

- Candidates: ova-core, Blood runtime
- Statement: Something runs mailbox processing for each actor.
- Note: The capability is required. The owner is not known, because no public Blood specification was found.

### `mailbox`

- Candidates: ova-core, Blood runtime
- Statement: Each actor has its own queue, processed one message at a time.
- Note: Same candidates as dispatcher.

### `bounded-mailbox`

- Candidates: ova-core, Blood runtime
- Statement: A full mailbox is a defined failure, not an unbounded leak.
- Note: Follows the mailbox owner. The first policy can be reject and dead-letter. That policy is not a reason to assign the owner.

### `pipe-to`

- Candidates: ova-core, absent
- Statement: An async result is delivered back into the actor's mailbox as a message.
- Note: In the product if Blood has async work outside the actor. Absent if all effects are already messages. Akka calls this pipeTo.

## Exclusions

Implementation copies these into `excluded.md`. It must not turn one into a library.

### `classic-untyped-api`

- Akka: classic actors
- Statement: There is no second public API of untyped actors.
- Why: Akka and Pekko still carry classic beside typed. That split is historical debt.

### `virtual-actors`

- Akka: none
- Statement: Actors are created and stopped explicitly. They do not virtually exist forever.
- Why: Orleans grains and Proto.Actor virtual actors are the alternative. The template is Akka. Sharding, passivation, and durable reminders are the capabilities that cover the useful part.

### `language-bindings`

- Akka: Akka Edge Rust
- Statement: There are no bindings to or from other languages.
- Why: The human excluded these. Proto.Actor's cross-language pitch is the thing this product is not.

### `java-serialization`

- Akka: Java serialization
- Statement: No serializer executes a type named by the payload.
- Why: The allowlist on `serialization` is the capability. This exclusion names the attack.

### `osgi`

- Akka: Pekko OSGi
- Statement: There is no OSGi library.
- Why: Pekko still documents it. It is not part of this product.

### `connector-catalog`

- Akka: Alpakka long tail
- Statement: The product does not contain the Alpakka catalog.
- Why: The fetched index includes AMQP, Cassandra, Geode, Solr, S3, SNS, SQS, MQTT, MongoDB, FTP, HBase, BigQuery, and others. Those enter only by a later edit that names one. `connector-spi` and `first-connector` are the commitment.

### `grpc-adapter`

- Akka: Akka gRPC
- Statement: There is no gRPC library.
- Why: gRPC is the usual bridge to other languages. The human excluded those bridges. HTTP stays, because it is a protocol, and it is a library in this composition.

### `distributed-transactions`

- Akka: gap
- Statement: There are no transactions across actors.
- Why: Orleans has grain transactions. They hide the failure model actors exist to expose. A later composition edit can add this only by stating the failure model it still preserves.

### `selective-receive`

- Akka: none
- Statement: A behavior cannot scan its mailbox and pick a message out of order.
- Why: Erlang has selective receive. Akka does not. Reopen only if Blood already has it. This composition does not reopen it.

### `paid-telemetry`

- Akka: Akka Insights
- Statement: Observability is not a separately licensed product.
- Why: The Akka dependencies page lists Insights as a commercial matrix beside the libraries. Metrics, tracing, diagnostics, and the dashboard are capabilities instead.

## GitHub project mirror

The composition is also a set of issues on `khatam-ai/ova`, added to organization project 1. The project stays as inspected: table view **OvaProject Default View**, grouped by Parent issue, status values Todo / In Progress / Done, Priority and Effort present with no options. Do not add options, labels, or status values. Do not create milestones.

Issue shape:

| Issue | Title | Parent | Status | Label |
| --- | --- | --- | --- | --- |
| One per library | library id | none | Todo | none |
| One per capability | capability id | its library issue | Todo | none |
| One grouping issue | `unresolved` | none | Todo | none |
| One per unresolved record | unresolved id | `unresolved` | Todo | none |
| One grouping issue | `excluded` | none | Todo | none |
| One per exclusion | exclusion id | `excluded` | Todo | `wontfix` |

Body of a library issue is its statement. Body of a capability issue is its statement, `akka`, and `uses`. Body of an unresolved issue is its statement, candidates, and note. Body of an exclusion is its statement and why. `uses` in a body is a reference, not an order.

Creation order follows design.md, so the board order matches the composition. Do not set Assignees, Milestone, Priority, Effort, or Reviewers.

`wontfix` is the existing repository label. It marks exclusions as composition records, not work. Do not close them. Closing them would make Sub-issues progress look finished.

## Risks / Trade-offs

- [Composition read as a build order] → `README.md` says `uses` is not an order, and no file contains a phase, a sequence number, or an estimate.
- [Apply re-decides the set] → tasks check ids. Adding an id is an edit to this design, not a writing flourish.
- [Unresolved owners get assigned by tone] → `unresolved.md` is a separate file, and tasks fail if those ids appear under a library.
- [Deliberations land in `ova-docs/`] → the path is `deliberations/`. Tasks fail if the files appear under `ova-docs/`.
- [`ova-clustering` invites a child-library split during this change] → parent is `none` for every library. A split is a later composition edit.
- [117 issues look like a backlog to implement] → exclusions carry `wontfix`. Unresolved issues name candidates and do not assign an owner. No issue contains a phase or an estimate.

## Migration Plan

Add `deliberations/` and the four files. Add the issues and project items described above. Do not add code, dependencies, or library directories. Rollback is deleting `deliberations/`, closing the issues created by this change, and removing their project items.

## Open Questions

None for this change. Owner questions are records in `unresolved.md`, not questions that change the file set. The first connector's external system is a note on `first-connector`, not a task fork.
