# Design

## Context

See proposal.md for why. The board is organization project 1, view **OvaProject Default View**, grouped by Parent issue. Status is Todo / In Progress / Done. Priority and Effort exist and have no options. Issues already exist. This change only moves them.

`deliberations/libraries.md` is the capability source. Child order below was computed from it: same-parent `uses` first, document order on ties. One cycle exists. It is broken below, not ignored.

## Goals / Non-Goals

**Goals:**

- Name the order records, then the GitHub call that applies them.
- Give implementation a closed sequence so it does not re-decide order while dragging tickets.

**Non-Goals:**

- A second ordering rule, such as a ready-leaf predicate.
- New project fields.

## Decisions

### 1. Order record, before any GitHub call

| Field | Shape |
| --- | --- |
| rank | integer, 1-based, unique among siblings |
| title | existing issue title, unchanged |
| parent | parent issue title, or `none` for a top-level issue |

Top-level order is the order of parent issues. Child order is the order of issues that share a parent. An issue keeps its title, body, status, labels, and parent link.

### 2. Parent order

Implementation parents, in order:

1. `ova-core`
2. `ova-persistence`
3. `ova-stream`
4. `ova-clustering`
5. `ova-projection`
6. `ova-http`
7. `ova-connectors`
8. `ova-management`
9. `ova-telemetry`
10. `ova-workflow`

After those, not implementation work:

11. `unresolved`
12. `excluded`
13. `ova-docs`

`ova-docs` stays an issue and a directory. It is last so it is not a work module. Documentation is part of implementing each capability. This change does not add a documentation task to each capability issue. That would be a second edit. The position is the signal.

### 3. Child rule

Inside one parent, order by same-parent `uses`. A capability follows every sibling it uses. If two are both ready, the one earlier in `deliberations/libraries.md` comes first. A `uses` target in another parent does not move the child. The parent order already accounts for that.

`ova-projection` has a cycle: `projections` uses `offset-store`, and `offset-store` uses `projections`. Break it in this order only: `offset-store`, then `projections`. The SPI comes before the consumer. Do not edit `deliberations/` to pretend the cycle is gone.

`unresolved` and `excluded` have no `uses`. Their child order is the document order.

### 4. Child sequences

`ova-core`: actor-ref, actor-path, actor-address, location-transparency, receptionist, actor-selection, spawn, stop, watch, lifecycle-signals, actor-system, coordinated-shutdown, tell, ask, typed-protocol, message-adapter, stash, dead-letters, delivery-contract, supervision, backoff-restart, isolation, timers, test-time-control, behavior-switch, routers, local-event-stream, circuit-breaker, priority-mailbox, serialization, schema-evolution, config, logging, actor-testkit.

`priority-mailbox` stays in that slot. Its note still depends on the unresolved mailbox. This change does not pull it out of `ova-core` and does not move it to the end.

`ova-persistence`: journal-spi, event-sourcing, snapshots, durable-state, persistence-query, event-tags, event-retention, replicated-event-sourcing, reference-journal, durable-reminders, reliable-delivery, persistence-testkit.

`ova-stream`: streams, stream-graphs, actor-stream-interop, stream-io, stream-refs, stream-testkit.

`ova-clustering`: remote-transport, remote-deploy, node-security, membership, failure-detector, split-brain-resolution, cluster-roles, discovery, graceful-leave, cluster-client, rolling-upgrade, multi-dc, sharding, shard-allocation, remember-entities, sharded-daemon, resource-aware-placement, cluster-pubsub, distributed-data, leases, singleton, passivation, multi-node-testkit.

`ova-projection`: offset-store, projections.

`ova-http`: http-server, http-client, marshalling, websockets.

`ova-management`: cluster-bootstrap, health, diagnostics.

`ova-telemetry`: metrics, tracing, dashboard.

`ova-connectors`: connector-spi, first-connector.

`ova-workflow`: workflows.

`unresolved`: dispatcher, mailbox, bounded-mailbox, pipe-to.

`excluded`: classic-untyped-api, virtual-actors, language-bindings, java-serialization, osgi, connector-catalog, grpc-adapter, distributed-transactions, selective-receive, paid-telemetry.

`ova-docs` has no children.

### 5. GitHub call

Use `updateProjectV2ItemPosition` on project `PVT_kwDOFFfcI84BxhcE`. Place each item after the previous sibling in the recorded order. Do not create items. Do not set Status, Priority, Effort, Assignees, Milestone, or labels.

The view groups by Parent issue. Parent position is what makes the groups follow the parent order. Child position is what makes siblings follow the child order. If the view has a field sort that hides position, clear that sort on **OvaProject Default View** so position is the visible order. Do not add a field. Do not change the group-by.

Alternative considered: write the rank into the issue title. Rejected. Titles are the ids. Alternative considered: fill Priority. Rejected. That field has no options, and options would be a second ranking system.

## Risks / Trade-offs

- [View sort hides the new position] → the task clears the sort if a check shows the visible order is not the recorded order. Group-by stays Parent issue.
- [Cycle break disagrees with `uses`] → design names the one break. Apply does not edit deliberations to match.
- [ova-docs looks like work because the issue stays open] → it is last, and the task does not put it among the ten implementation parents.

## Migration Plan

Reorder existing items. Rollback is another position update. No issue is closed, opened, or edited except that no body edit is required. Do not edit bodies.

## Open Questions

None. The parent list is the one the human left standing after removing `ova-docs`. The child rule is the top-down step applied to the records already in `deliberations/`.
