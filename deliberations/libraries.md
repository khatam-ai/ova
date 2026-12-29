# Libraries

This cut is flat. Every parent is none. `uses` is not a build order.

## `ova-core`

- Parent: none
- Directory: `ova-core/`
- Statement: Local actor runtime: identity, lifecycle, messaging, supervision, and the process-local contracts other libraries sit on.

### `actor-ref`

- Library: `ova-core`
- Akka: ActorRef
- Uses: none
- Statement: A caller holds a typed reference and sends to it without touching the mailbox.

### `actor-path`

- Library: `ova-core`
- Akka: ActorPath
- Uses: actor-ref
- Statement: A hierarchical name locates an actor under a guardian.

### `actor-address`

- Library: `ova-core`
- Akka: Address
- Uses: actor-path
- Statement: An address adds system and node identity so the path type does not change when another library delivers remotely.

### `location-transparency`

- Library: `ova-core`
- Akka: location transparency
- Uses: actor-address
- Statement: Tell and ask keep the same shape for a local and a remote target.

### `receptionist`

- Library: `ova-core`
- Akka: Receptionist
- Uses: actor-ref
- Statement: A local registry maps a typed key to actor refs.

### `actor-selection`

- Library: `ova-core`
- Akka: actorSelection
- Uses: actor-path
- Statement: Path lookup exists, and it is not the primary API.
- Note: Typed actors prefer refs and the receptionist.

### `spawn`

- Library: `ova-core`
- Akka: spawn
- Uses: actor-ref
- Statement: A behavior creates a child it owns.

### `stop`

- Library: `ova-core`
- Akka: stop
- Uses: spawn
- Statement: An actor stops itself or a child it owns. Further messages become dead letters.

### `watch`

- Library: `ova-core`
- Akka: watch / Terminated
- Uses: stop
- Statement: An actor observes another actor's termination.

### `lifecycle-signals`

- Library: `ova-core`
- Akka: pre-start / post-stop
- Uses: spawn
- Statement: A behavior receives start and stop signals.

### `actor-system`

- Library: `ova-core`
- Akka: ActorSystem
- Uses: spawn
- Statement: One system root owns guardians, config, and shutdown.

### `coordinated-shutdown`

- Library: `ova-core`
- Akka: CoordinatedShutdown
- Uses: actor-system
- Statement: Shutdown runs named phases that other libraries may register work into.
- Note: The phase list is a hook on this library. Which libraries register work is their own capabilities, not an order.

### `tell`

- Library: `ova-core`
- Akka: tell
- Uses: actor-ref
- Statement: Send does not wait for a reply.
- Note: Forward is a pattern on tell, not a capability.

### `ask`

- Library: `ova-core`
- Akka: ask
- Uses: tell
- Statement: A request carries a timeout and expects one reply.

### `typed-protocol`

- Library: `ova-core`
- Akka: typed Behavior
- Uses: tell
- Statement: Each behavior accepts a closed set of messages. There is no untyped public inbox.
- Note: The envelope must be able to carry opaque correlation context.

### `message-adapter`

- Library: `ova-core`
- Akka: message adapter
- Uses: typed-protocol
- Statement: A parent maps a child protocol into its own protocol.

### `stash`

- Library: `ova-core`
- Akka: stash
- Uses: typed-protocol
- Statement: A behavior buffers messages it cannot handle yet, then restores them in order.

### `dead-letters`

- Library: `ova-core`
- Akka: dead letters
- Uses: tell
- Statement: A message to a stopped or missing actor is observable.

### `delivery-contract`

- Library: `ova-core`
- Akka: message delivery reliability
- Uses: tell
- Statement: Default delivery is at-most-once, order is per sender-receiver pair, and there is no global order.

### `supervision`

- Library: `ova-core`
- Akka: supervisor strategy
- Uses: spawn
- Statement: A parent handles child failure by restart, stop, or escalate.
- Note: Resume is not a public strategy. Typed behaviors do not mutate in place.

### `backoff-restart`

- Library: `ova-core`
- Akka: BackoffSupervisor
- Uses: supervision
- Statement: A restarting child delays and backs off, so a crash loop cannot pin the processor.

### `isolation`

- Library: `ova-core`
- Akka: actor isolation
- Uses: supervision
- Statement: An actor does not share mutable state with another actor.
- Note: A contract this composition states. Not a proof of Blood's memory model.

### `timers`

- Library: `ova-core`
- Akka: Timers
- Uses: typed-protocol
- Statement: An actor schedules a message to itself and cancels it. The timer does not survive process death.

### `test-time-control`

- Library: `ova-core`
- Akka: testkit manual time
- Uses: timers
- Statement: A test advances actor timers without sleeping.

### `behavior-switch`

- Library: `ova-core`
- Akka: become
- Uses: typed-protocol
- Statement: The next behavior is the state machine. A separate state-machine library is not in the composition.

### `routers`

- Library: `ova-core`
- Akka: routers
- Uses: spawn
- Statement: Pool and group routers fan out locally.
- Note: Scatter-gather and tail-chopping are router strategies, not capabilities. Cluster fan-out is sharding or cluster pub-sub.

### `local-event-stream`

- Library: `ova-core`
- Akka: EventStream
- Uses: actor-system
- Statement: Process-local pub-sub carries system events and dead letters.

### `circuit-breaker`

- Library: `ova-core`
- Akka: CircuitBreaker
- Uses: ask
- Statement: A utility opens after repeated failures and rejects new calls until it closes.
- Note: A utility in this library, not an actor primitive.

### `priority-mailbox`

- Library: `ova-core`
- Akka: priority mailbox
- Uses: none
- Statement: A defined subset of messages can jump an actor's queue.
- Note: Uses the mailbox, whose owner is unresolved. The capability stays here as a contract on whatever queue the actor has. System messages are not this capability.

### `serialization`

- Library: `ova-core`
- Akka: serialization
- Uses: typed-protocol
- Statement: A serializer SPI takes a manifest and a version. One local format is enough for the SPI to be real.
- Note: An allowlist is part of this capability. A serializer must not load a type named by the payload. The format itself may be Blood's. The SPI is this library's.

### `schema-evolution`

- Library: `ova-core`
- Akka: schema evolution
- Uses: serialization
- Statement: A message type can gain fields without making older bytes unreadable.

### `config`

- Library: `ova-core`
- Akka: config
- Uses: actor-system
- Statement: Configuration is hierarchical, and each library ships reference defaults.

### `logging`

- Library: `ova-core`
- Akka: logging
- Uses: actor-system
- Statement: Actors log through a facade.
- Note: SLF4J is a JVM binding. It is not the API.

### `actor-testkit`

- Library: `ova-core`
- Akka: actor testkit
- Uses: tell, test-time-control
- Statement: A test spawns a behavior, sends a message, and asserts the reply.

## `ova-stream`

- Parent: none
- Directory: `ova-stream/`
- Statement: Backpressured streams, and the stream edges other libraries use for IO and delivery across nodes.

### `streams`

- Library: `ova-stream`
- Akka: Akka Streams
- Uses: actor-system
- Statement: Source, flow, and sink run with backpressure.

### `stream-graphs`

- Library: `ova-stream`
- Akka: graphs
- Uses: streams
- Statement: Fan-in and fan-out use explicit junctions.

### `actor-stream-interop`

- Library: `ova-stream`
- Akka: actor interop
- Uses: streams, actor-ref
- Statement: An actor can be a source or a sink.

### `stream-io`

- Library: `ova-stream`
- Akka: stream IO
- Uses: streams
- Statement: File and byte-stream endpoints are streams, not a second IO model.
- Note: If Blood already has async IO, this capability adapts it. It does not add a parallel stack.

### `stream-refs`

- Library: `ova-stream`
- Akka: StreamRefs
- Uses: streams, remote-transport
- Statement: A stream can cross a node boundary without a custom framing protocol.

### `stream-testkit`

- Library: `ova-stream`
- Akka: stream testkit
- Uses: streams
- Statement: A test asserts a stream's outputs, including backpressure.

## `ova-clustering`

- Parent: none
- Directory: `ova-clustering/`
- Statement: Node-to-node delivery, membership, placement, and the small distributed data tools that sit on membership.

### `remote-transport`

- Library: `ova-clustering`
- Akka: akka-remote / Artery
- Uses: actor-address, serialization
- Statement: Nodes exchange actor messages over a dedicated transport.
- Note: Classic remoting is not copied. Pekko marks it deprecated. The protocol has a slot for node identity so authentication does not break the wire format.

### `remote-deploy`

- Library: `ova-clustering`
- Akka: remote deployment
- Uses: remote-transport, spawn
- Statement: A parent can spawn a child on a named node.
- Note: Sharding is the placement model for entity-keyed actors. This capability is not that model.

### `node-security`

- Library: `ova-clustering`
- Akka: remote security
- Uses: remote-transport
- Statement: Nodes authenticate each other. TLS is the expected mechanism.

### `membership`

- Library: `ova-clustering`
- Akka: Cluster
- Uses: remote-transport
- Statement: Nodes join, become up, leave, go unreachable, and go down, with no single coordinator.
- Note: Gossip is the dissemination mechanism, not a capability.

### `failure-detector`

- Library: `ova-clustering`
- Akka: phi accrual failure detector
- Uses: membership
- Statement: Suspicion marks a node unreachable. Only an explicit decision marks it down.

### `split-brain-resolution`

- Library: `ova-clustering`
- Akka: split brain resolver
- Uses: failure-detector
- Statement: A partitioned cluster has one documented downing strategy.

### `cluster-roles`

- Library: `ova-clustering`
- Akka: cluster roles
- Uses: membership
- Statement: A node advertises roles, and placement can require one.

### `discovery`

- Library: `ova-clustering`
- Akka: akka-discovery
- Uses: membership
- Statement: Contact points come from config or DNS.
- Note: Kubernetes API discovery is a method on this capability, not another capability.

### `graceful-leave`

- Library: `ova-clustering`
- Akka: cluster leave
- Uses: membership, coordinated-shutdown
- Statement: A node hands off work, leaves, and then the process exits.

### `cluster-client`

- Library: `ova-clustering`
- Akka: Cluster Client
- Uses: membership
- Statement: A process outside the cluster can address actors inside it.

### `rolling-upgrade`

- Library: `ova-clustering`
- Akka: rolling update
- Uses: membership, schema-evolution
- Statement: Two adjacent versions of the libraries can sit in one cluster during an upgrade.
- Note: The compatibility rule is not part of this composition.

### `multi-dc`

- Library: `ova-clustering`
- Akka: Distributed Cluster
- Uses: membership, replicated-event-sourcing
- Statement: One logical service spans regions.

### `sharding`

- Library: `ova-clustering`
- Akka: Cluster Sharding
- Uses: membership
- Statement: An entity id resolves to one actor somewhere in the cluster.

### `shard-allocation`

- Library: `ova-clustering`
- Akka: allocation strategy
- Uses: sharding
- Statement: One documented strategy places shards.

### `remember-entities`

- Library: `ova-clustering`
- Akka: remember entities
- Uses: sharding, event-sourcing
- Statement: Entities come back after rebalance or node loss.

### `singleton`

- Library: `ova-clustering`
- Akka: Cluster Singleton
- Uses: membership, leases
- Statement: At most one instance of a named actor runs in the cluster.

### `sharded-daemon`

- Library: `ova-clustering`
- Akka: ShardedDaemonProcess
- Uses: sharding
- Statement: A fixed number of workers runs, not one actor per entity id.

### `resource-aware-placement`

- Library: `ova-clustering`
- Akka: gap
- Uses: shard-allocation
- Statement: Placement can consider CPU and memory.
- Note: Orleans placement. Akka's first allocation strategy does not do this. The capability is still in this library.

### `cluster-pubsub`

- Library: `ova-clustering`
- Akka: distributed pub-sub
- Uses: membership
- Statement: A publish reaches subscribers on other nodes.

### `distributed-data`

- Library: `ova-clustering`
- Akka: Distributed Data
- Uses: membership
- Statement: CRDTs replicate small, eventually consistent data with low latency.
- Note: Not the public API of shard allocation.

### `leases`

- Library: `ova-clustering`
- Akka: akka-coordination
- Uses: membership
- Statement: A lease protects exclusive work across a partition.

### `passivation`

- Library: `ova-clustering`
- Akka: passivation
- Uses: stop, sharding
- Statement: An idle entity stops and can be restored from events or durable state.

### `multi-node-testkit`

- Library: `ova-clustering`
- Akka: multi-node testkit
- Uses: membership
- Statement: A test forms more than one node in one run.

## `ova-persistence`

- Parent: none
- Directory: `ova-persistence/`
- Statement: Journals, event sourcing, durable state, and the query surface other libraries read.

### `journal-spi`

- Library: `ova-persistence`
- Akka: persistence plugin SPI and TCK
- Uses: serialization
- Statement: A journal plugin passes a TCK. This library does not embed a database.

### `event-sourcing`

- Library: `ova-persistence`
- Akka: EventSourcedBehavior
- Uses: journal-spi
- Statement: State is a fold of persisted events and is recovered by replay.

### `snapshots`

- Library: `ova-persistence`
- Akka: snapshot store
- Uses: event-sourcing
- Statement: Recovery can start from a snapshot instead of the first event.

### `durable-state`

- Library: `ova-persistence`
- Akka: DurableStateBehavior
- Uses: journal-spi
- Statement: An actor persists its latest state without an event log.
- Note: Same plugin family as the journal, different behavior.

### `persistence-query`

- Library: `ova-persistence`
- Akka: Persistence Query
- Uses: event-sourcing
- Statement: A consumer reads a journal as a stream of events by offset.

### `event-tags`

- Library: `ova-persistence`
- Akka: event tags
- Uses: event-sourcing
- Statement: An event can be tagged for a consumer.

### `event-retention`

- Library: `ova-persistence`
- Akka: delete events
- Uses: persistence-query
- Statement: Old events can be deleted under a documented rule.

### `replicated-event-sourcing`

- Library: `ova-persistence`
- Akka: Replicated Event Sourcing
- Uses: event-sourcing, multi-dc
- Statement: The same entity can accept writes in more than one region.

### `reference-journal`

- Library: `ova-persistence`
- Akka: gap
- Uses: journal-spi
- Statement: One local journal ships with the SPI so a plugin can be exercised without a database.
- Note: Akka ships Cassandra, JDBC, R2DBC, and DynamoDB as peer plugins. This composition does not. A production plugin is a later composition edit, not a library in this cut.

### `durable-reminders`

- Library: `ova-persistence`
- Akka: gap
- Uses: timers, durable-state
- Statement: A timer fires after restart and passivation.
- Note: Orleans reminders. Akka timers do not do this.

### `reliable-delivery`

- Library: `ova-persistence`
- Akka: reliable delivery / AtLeastOnceDelivery
- Uses: delivery-contract, event-sourcing
- Statement: A named mechanism retries until the receiver confirms. It is not the default delivery.
- Note: Akka splits a cluster tool and a persistence tool. One capability covers both. It lives here because the durable form is the one that counts.

### `persistence-testkit`

- Library: `ova-persistence`
- Akka: persistence testkit
- Uses: event-sourcing
- Statement: A test recovers an event-sourced behavior without a real database.

## `ova-projection`

- Parent: none
- Directory: `ova-projection/`
- Statement: Read-side consumers that store an offset and retry. Not the journal, and not a workflow.

### `projections`

- Library: `ova-projection`
- Akka: Akka Projections
- Uses: persistence-query, streams, offset-store
- Statement: A consumer reads a source, stores an offset, and retries.

### `offset-store`

- Library: `ova-projection`
- Akka: projection offset store
- Uses: projections
- Statement: Offset storage is an SPI.
- Note: Exactly-once is a property of a particular store, not a promise of the SPI.

## `ova-http`

- Parent: none
- Directory: `ova-http/`
- Statement: Streaming HTTP server and client. A protocol library, not a language binding.

### `http-server`

- Library: `ova-http`
- Akka: Akka HTTP server
- Uses: streams
- Statement: A streaming HTTP server terminates requests in the process.

### `http-client`

- Library: `ova-http`
- Akka: Akka HTTP client
- Uses: streams
- Statement: A streaming HTTP client issues requests.

### `marshalling`

- Library: `ova-http`
- Akka: HTTP marshalling
- Uses: http-server
- Statement: A format plugs into HTTP. Jackson, Spray JSON, and XML are not libraries.

### `websockets`

- Library: `ova-http`
- Akka: WebSocket
- Uses: http-server
- Statement: A connection can upgrade to a bidirectional stream of messages.

## `ova-management`

- Parent: none
- Directory: `ova-management/`
- Statement: Process and cluster operations: forming a cluster, health, and diagnostics.

### `cluster-bootstrap`

- Library: `ova-management`
- Akka: cluster bootstrap
- Uses: discovery, membership
- Statement: A cluster can form without a hand-maintained seed list.

### `health`

- Library: `ova-management`
- Akka: Akka Management
- Uses: actor-system
- Statement: A process exposes liveness and readiness. Readiness can include cluster membership.

### `diagnostics`

- Library: `ova-management`
- Akka: Akka Diagnostics
- Uses: config
- Statement: A config checker and a processor-starvation warning run in the process.
- Note: The processor is the unresolved dispatcher. The warning stays in this library.

## `ova-telemetry`

- Parent: none
- Directory: `ova-telemetry/`
- Statement: First-party metrics, traces, and an operator view. Not a separately licensed product.

### `metrics`

- Library: `ova-telemetry`
- Akka: cluster metrics
- Uses: actor-system
- Statement: Mailboxes, actors, and cluster membership expose counters and histograms.

### `tracing`

- Library: `ova-telemetry`
- Akka: gap
- Uses: metrics, typed-protocol
- Statement: A trace can follow one logical operation across actors.
- Note: Akka.NET documents OpenTelemetry. Akka's equivalent depth on the dependencies page is the commercial Insights product, which is excluded.

### `dashboard`

- Library: `ova-telemetry`
- Akka: gap
- Uses: metrics, health
- Statement: An operator can see nodes and entities from this library.
- Note: Orleans 10 ships a dashboard. Akka does not, on the page that was read.

## `ova-connectors`

- Parent: none
- Directory: `ova-connectors/`
- Statement: The connector SPI and one first connector. Not a catalog.

### `connector-spi`

- Library: `ova-connectors`
- Akka: Alpakka
- Uses: streams
- Statement: A connector is a stream source or sink plus a client, behind a small SPI.

### `first-connector`

- Library: `ova-connectors`
- Akka: Alpakka Kafka, or a SQL connector
- Uses: connector-spi
- Statement: The composition includes one connector to an external system.
- Note: The system is not chosen. Kafka and one SQL store are the two candidates. Choosing is not this change.

## `ova-workflow`

- Parent: none
- Directory: `ova-workflow/`
- Statement: Durable multi-step processes. Not a projection.

### `workflows`

- Library: `ova-workflow`
- Akka: gap
- Uses: durable-reminders, event-sourcing
- Statement: A multi-step process survives restarts and records each step.
- Note: Temporal-shaped. Projections do not cover this.

## `ova-docs`

- Parent: none
- Directory: `ova-docs/`
- Statement: User-facing documentation of the libraries. No actor capabilities. Not the deliberations directory.
