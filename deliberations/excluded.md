# Excluded

These are not libraries. The product does not contain them.

## `classic-untyped-api`

- Akka: classic actors
- Statement: There is no second public API of untyped actors.
- Why: Akka and Pekko still carry classic beside typed. That split is historical debt.

## `virtual-actors`

- Akka: none
- Statement: Actors are created and stopped explicitly. They do not virtually exist forever.
- Why: Orleans grains and Proto.Actor virtual actors are the alternative. The template is Akka. Sharding, passivation, and durable reminders are the capabilities that cover the useful part.

## `language-bindings`

- Akka: Akka Edge Rust
- Statement: There are no bindings to or from other languages.
- Why: The human excluded these. Proto.Actor's cross-language pitch is the thing this product is not.

## `java-serialization`

- Akka: Java serialization
- Statement: No serializer executes a type named by the payload.
- Why: The allowlist on `serialization` is the capability. This exclusion names the attack.

## `osgi`

- Akka: Pekko OSGi
- Statement: There is no OSGi library.
- Why: Pekko still documents it. It is not part of this product.

## `connector-catalog`

- Akka: Alpakka long tail
- Statement: The product does not contain the Alpakka catalog.
- Why: The fetched index includes AMQP, Cassandra, Geode, Solr, S3, SNS, SQS, MQTT, MongoDB, FTP, HBase, BigQuery, and others. Those enter only by a later edit that names one. `connector-spi` and `first-connector` are the commitment.

## `grpc-adapter`

- Akka: Akka gRPC
- Statement: There is no gRPC library.
- Why: gRPC is the usual bridge to other languages. The human excluded those bridges. HTTP stays, because it is a protocol, and it is a library in this composition.

## `distributed-transactions`

- Akka: gap
- Statement: There are no transactions across actors.
- Why: Orleans has grain transactions. They hide the failure model actors exist to expose. A later composition edit can add this only by stating the failure model it still preserves.

## `selective-receive`

- Akka: none
- Statement: A behavior cannot scan its mailbox and pick a message out of order.
- Why: Erlang has selective receive. Akka does not. Reopen only if Blood already has it. This composition does not reopen it.

## `paid-telemetry`

- Akka: Akka Insights
- Statement: Observability is not a separately licensed product.
- Why: The Akka dependencies page lists Insights as a commercial matrix beside the libraries. Metrics, tracing, diagnostics, and the dashboard are capabilities instead.
