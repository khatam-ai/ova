# Deliberations

This directory is spec deliberation. It is not a library module. It is not `ova-docs/`. Product documentation of the libraries, when it exists, belongs in `ova-docs/`. Nothing in this directory is library code.

The files here are the composition of Ova: which libraries exist, which capabilities each one owns, which owners are not decided, and what the product does not contain. They are not a roadmap. The field `uses` is not a build order. It names another record the statement refers to.

Library ids are composition names, not Blood package names. This cut's libraries are flat. Every library parent is none. A later edit of this composition can name a parent. That edit is not scheduled here.

The human decided that Ova is an opinionated actor toolkit for the Blood language, modeled on Akka. These files record that decision. They do not remake it.

## Record kinds

Library. Fields: id, parent, directory, statement. A directory value of `not in tree` means this composition names the library and does not create the directory.

Capability. Fields: id, library, akka, uses, statement, and a note only when the statement needs a constraint. Each capability belongs to exactly one library.

Unresolved. Fields: id, candidates, statement, note. The capability is required, or might be absent, and no library owns it yet.

Exclusion. Fields: id, akka, statement, why. The product does not contain this. An exclusion is not a library.

An id appears in exactly one of those three files besides this one: `libraries.md`, `unresolved.md`, or `excluded.md`.

## Sources

Cited from the pages read while building this composition. Do not replace them with memory.

- Akka Dependencies 26.11.3, core 2.11.1, at https://doc.akka.io/libraries/akka-dependencies/current/, and the overview page beside it.
- Alpakka 11.0.2 connector index.
- Apache Pekko current docs table of contents. Same module map as Akka, Apache license.
- Microsoft Orleans overview: grains, silos, persistence, timers, reminders, streams, transactions, placement, dashboard.
- Proto.Actor docs navigation: Actors, Remote, Cluster, Observability, Persistence, Testing. Go and .NET.
- Akka.NET getting-started navigation: remoting, clustering, sharding, persistence, health, OpenTelemetry.
- No public Blood specification was found. These files do not invent Blood's runtime.

Pekko is the same map under the Apache license. Orleans is the source of the gaps named on durable reminders, resource-aware placement, the dashboard, and of the excluded virtual-actor and cross-actor transaction models. Proto.Actor is the cross-language alternative excluded here. Akka.NET is a port of the Akka map. Its hosting docs name OpenTelemetry. The page that was read does not show an Alpakka-width catalog.
